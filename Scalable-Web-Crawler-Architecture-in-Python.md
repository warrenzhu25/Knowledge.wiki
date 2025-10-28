# Scalable Web Crawler Architecture in Python

## Table of Contents
1. [System Architecture Overview](#system-architecture-overview)
2. [Component Details](#component-details)
3. [Python Implementation](#python-implementation)
4. [Deployment & Scaling](#deployment--scaling)
5. [Performance Optimization](#performance-optimization)

## System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    API Gateway / Load Balancer                       │
│                  (nginx / AWS ALB / k8s Ingress)                     │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        URL Frontier Service                          │
│  ┌───────────────┐  ┌───────────────┐  ┌──────────────────┐        │
│  │ Priority Queue│  │ Politeness    │  │ Dedup Filter     │        │
│  │ (Redis Sorted │  │ Manager       │  │ (Bloom + Redis)  │        │
│  │  Sets)        │  │ (Per-domain   │  │                  │        │
│  │               │  │  rate limit)  │  │                  │        │
│  └───────────────┘  └───────────────┘  └──────────────────┘        │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        Message Queue Layer                           │
│              ┌──────────────┐        ┌──────────────┐               │
│              │  Kafka/      │        │  RabbitMQ    │               │
│              │  RabbitMQ    │   OR   │  (Celery)    │               │
│              │              │        │              │               │
│              │ - Partitioned│        │ - Exchanges  │               │
│              │ - Replicated │        │ - Dead Letter│               │
│              └──────────────┘        └──────────────┘               │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Distributed Worker Pool                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │  Worker 1    │  │  Worker 2    │  │  Worker N    │              │
│  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │              │
│  │  │Fetcher │  │  │  │Fetcher │  │  │  │Fetcher │  │              │
│  │  │(aiohttp│  │  │  │(aiohttp│  │  │  │(aiohttp│  │              │
│  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │              │
│  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │              │
│  │  │Parser  │  │  │  │Parser  │  │  │  │Parser  │  │              │
│  │  │(lxml)  │  │  │  │(lxml)  │  │  │  │(lxml)  │  │              │
│  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │              │
│  │  ┌────────┐  │  │  ┌────────┐  │  │  ┌────────┐  │              │
│  │  │Extract │  │  │  │Extract │  │  │  │Extract │  │              │
│  │  └────────┘  │  │  └────────┘  │  │  └────────┘  │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  (Auto-scaling: 10-1000+ instances)                                 │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Storage Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ URL Database │  │ Content Store│  │ Metadata DB  │              │
│  │              │  │              │  │              │              │
│  │ PostgreSQL   │  │ S3 / MinIO   │  │ MongoDB /    │              │
│  │ (Sharded)    │  │ (Distributed)│  │ Cassandra    │              │
│  │              │  │              │  │              │              │
│  │ - URL status │  │ - Raw HTML   │  │ - Extracted  │              │
│  │ - Crawl meta │  │ - Binary     │  │   data       │              │
│  │ - Links      │  │   content    │  │ - Timestamps │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Search & Analytics Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Elasticsearch│  │ Prometheus   │  │ Grafana      │              │
│  │ (Full-text   │  │ (Metrics)    │  │ (Dashboard)  │              │
│  │  search)     │  │              │  │              │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
```

### Architecture Principles

1. **Horizontal Scalability**: Every component can scale independently
2. **Fault Tolerance**: No single point of failure
3. **Politeness**: Respect robots.txt and rate limits
4. **Efficiency**: Deduplication, caching, and connection pooling
5. **Observability**: Comprehensive metrics and logging

---

## Component Details

### 1. URL Frontier Service

**Purpose**: Manages the queue of URLs to be crawled with priority and politeness.

**Key Features**:
- Priority-based URL selection
- Per-domain rate limiting (politeness)
- Deduplication using Bloom filters and Redis
- URL normalization and canonicalization
- Robots.txt compliance

**Data Structures**:
```python
# Redis data structures used:
# 1. Sorted Sets for priority queues
#    Key: "frontier:priority:{priority_level}"
#    Score: timestamp + priority_score
#    Value: URL

# 2. Hash for URL metadata
#    Key: "url:metadata:{url_hash}"
#    Fields: {url, domain, depth, parent_url, discovered_at}

# 3. Set for visited URLs
#    Key: "visited:urls"
#    Value: URL hash

# 4. Hash for domain politeness
#    Key: "domain:last_access"
#    Field: domain
#    Value: last_access_timestamp
```

**Implementation Considerations**:
- Use Redis Sorted Sets for O(log N) priority queue operations
- Bloom filter for fast probabilistic deduplication (99.99% accuracy)
- Back-pressure handling when workers are slow
- URL normalization (lowercase, remove fragments, sort query params)

---

### 2. Message Queue Layer

**Purpose**: Decouples URL frontier from workers, provides reliable message delivery.

**Options**:

**Option A: RabbitMQ + Celery**
- Pros: Easy integration, good for task queue patterns
- Cons: Lower throughput than Kafka
- Use case: Small to medium scale (< 10K msgs/sec)

**Option B: Apache Kafka**
- Pros: High throughput, better for stream processing
- Cons: More complex setup
- Use case: Large scale (> 10K msgs/sec)

**Features**:
- Message persistence
- At-least-once delivery guarantee
- Dead letter queues for failed jobs
- Priority queues (using multiple topics/queues)
- Backpressure management

---

### 3. Crawler Workers

**Purpose**: Fetch, parse, and extract data from web pages.

**Worker Responsibilities**:
1. **Fetch**: HTTP request with retries, timeout, user-agent
2. **Parse**: Extract links, content, metadata
3. **Extract**: Apply extraction rules (CSS selectors, XPath)
4. **Store**: Save raw HTML and extracted data
5. **Discover**: Send new URLs to frontier

**Concurrency Model**:
- Asyncio-based for I/O-bound operations
- 50-100 concurrent requests per worker
- Connection pooling and keep-alive
- DNS caching

**Error Handling**:
- Exponential backoff for retries (1s, 2s, 4s, 8s, 16s)
- Circuit breaker for problematic domains
- Timeout: 30 seconds for fetch
- Max retries: 3 attempts

---

### 4. Storage Layer

#### 4.1 URL Database (PostgreSQL)

**Schema**:
```sql
-- URLs table (sharded by domain hash)
CREATE TABLE urls (
    id BIGSERIAL PRIMARY KEY,
    url TEXT NOT NULL UNIQUE,
    url_hash CHAR(64) NOT NULL,
    domain VARCHAR(255) NOT NULL,
    status VARCHAR(20) NOT NULL, -- pending, crawling, completed, failed
    priority INTEGER DEFAULT 0,
    depth INTEGER DEFAULT 0,
    parent_url_id BIGINT REFERENCES urls(id),
    discovered_at TIMESTAMP DEFAULT NOW(),
    last_crawled_at TIMESTAMP,
    next_crawl_at TIMESTAMP,
    crawl_count INTEGER DEFAULT 0,
    http_status INTEGER,
    content_type VARCHAR(100),
    content_length BIGINT,
    error_message TEXT,
    INDEX idx_status_priority (status, priority DESC),
    INDEX idx_domain (domain),
    INDEX idx_next_crawl (next_crawl_at)
);

-- Crawl history
CREATE TABLE crawl_history (
    id BIGSERIAL PRIMARY KEY,
    url_id BIGINT NOT NULL REFERENCES urls(id),
    crawled_at TIMESTAMP DEFAULT NOW(),
    http_status INTEGER,
    response_time_ms INTEGER,
    content_hash CHAR(64),
    error_message TEXT
);

-- Domain metadata
CREATE TABLE domains (
    id SERIAL PRIMARY KEY,
    domain VARCHAR(255) NOT NULL UNIQUE,
    robots_txt TEXT,
    robots_txt_updated_at TIMESTAMP,
    crawl_delay INTEGER DEFAULT 1000, -- milliseconds
    last_accessed_at TIMESTAMP,
    total_urls INTEGER DEFAULT 0,
    active BOOLEAN DEFAULT TRUE
);
```

**Sharding Strategy**:
- Shard by domain hash (consistent hashing)
- 16-32 shards for horizontal scaling
- Each shard is a separate PostgreSQL instance

#### 4.2 Content Store (S3/MinIO)

**Structure**:
```
bucket: crawled-content
├── html/
│   ├── {domain}/
│   │   ├── {year}/{month}/{day}/
│   │   │   ├── {url_hash}.html.gz
│   │   │   └── {url_hash}.html.gz
├── binary/
│   ├── images/{domain}/{url_hash}.{ext}
│   ├── pdfs/{domain}/{url_hash}.pdf
│   └── videos/{domain}/{url_hash}.{ext}
```

**Features**:
- Compression (gzip) for HTML content
- Lifecycle policies (delete after 90 days)
- Versioning for recrawled content
- CDN integration for fast retrieval

#### 4.3 Metadata Store (MongoDB)

**Collections**:
```javascript
// Extracted data collection
{
  _id: ObjectId,
  url: String,
  url_hash: String,
  domain: String,
  crawled_at: ISODate,
  title: String,
  description: String,
  keywords: [String],
  headings: {
    h1: [String],
    h2: [String],
    h3: [String]
  },
  links: [
    {
      url: String,
      anchor_text: String,
      rel: String
    }
  ],
  images: [
    {
      src: String,
      alt: String,
      width: Number,
      height: Number
    }
  ],
  structured_data: Object, // JSON-LD, microdata
  custom_fields: Object // Domain-specific extraction
}
```

**Indexes**:
```javascript
db.extracted_data.createIndex({ url_hash: 1 }, { unique: true });
db.extracted_data.createIndex({ domain: 1, crawled_at: -1 });
db.extracted_data.createIndex({ "links.url": 1 });
db.extracted_data.createIndex({ crawled_at: -1 });
```

---

### 5. Cache Layer (Redis)

**Purpose**: Fast lookups, rate limiting, temporary storage.

**Data Stored**:
1. **URL Deduplication**: Visited URL hashes (Set)
2. **Robots.txt Cache**: Domain → robots.txt content (Hash, TTL: 24h)
3. **DNS Cache**: Domain → IP address (Hash, TTL: 1h)
4. **Rate Limiting**: Domain → last access time (Hash)
5. **Bloom Filter**: Probabilistic URL deduplication (Bitmap)

**Configuration**:
- Memory: 64-128 GB per instance
- Persistence: RDB snapshots every 5 minutes
- Eviction: LRU for non-critical data
- Clustering: 3-6 node cluster with replication

---

### 6. Robots.txt & Politeness Manager

**Purpose**: Respect website crawling policies.

**Features**:
- Parse and cache robots.txt files
- User-agent matching
- Crawl-delay enforcement
- Sitemap discovery
- URL allow/disallow rules

**Politeness Rules**:
1. **Default delay**: 1-2 seconds between requests to same domain
2. **Respect Crawl-delay**: Honor `Crawl-delay` directive in robots.txt
3. **Max concurrent**: 1 request per domain at a time
4. **Exponential backoff**: On 429 (Too Many Requests) or 503 errors
5. **User-agent**: Identify crawler with contact info

---

### 7. Monitoring & Observability

**Metrics** (Prometheus):
- URLs crawled per second
- Queue depth and lag
- Worker utilization (CPU, memory, network)
- HTTP status code distribution
- Response time percentiles (p50, p95, p99)
- Error rates by domain
- Storage usage

**Logging** (ELK Stack):
- Structured JSON logs
- Log levels: DEBUG, INFO, WARN, ERROR
- Distributed tracing (Jaeger/Zipkin)
- Log aggregation from all workers

**Alerting**:
- Queue depth > threshold
- Error rate > 5%
- Worker health checks failing
- Storage near capacity

---

## Python Implementation

### Project Structure

```
scalable-crawler/
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── kubernetes/
│   ├── deployment-frontier.yaml
│   ├── deployment-worker.yaml
│   └── service-redis.yaml
├── crawler/
│   ├── __init__.py
│   ├── config.py
│   ├── frontier/
│   │   ├── __init__.py
│   │   ├── url_frontier.py
│   │   ├── deduplicator.py
│   │   ├── politeness.py
│   │   └── priority_queue.py
│   ├── workers/
│   │   ├── __init__.py
│   │   ├── worker.py
│   │   ├── fetcher.py
│   │   ├── parser.py
│   │   └── extractor.py
│   ├── storage/
│   │   ├── __init__.py
│   │   ├── url_store.py
│   │   ├── content_store.py
│   │   ├── metadata_store.py
│   │   └── cache.py
│   ├── common/
│   │   ├── __init__.py
│   │   ├── robots.py
│   │   ├── utils.py
│   │   ├── dns_cache.py
│   │   └── metrics.py
│   └── api/
│       ├── __init__.py
│       └── app.py
└── tests/
    ├── __init__.py
    ├── test_frontier.py
    ├── test_worker.py
    └── test_storage.py
```

### requirements.txt

```txt
# HTTP & Async
aiohttp==3.9.1
httpx==0.25.2
asyncio==3.4.3

# Parsing
beautifulsoup4==4.12.2
lxml==5.0.0
html5lib==1.1

# Task Queue
celery==5.3.4
redis==5.0.1

# Database
psycopg2-binary==2.9.9
asyncpg==0.29.0
pymongo==4.6.1
motor==3.3.2  # Async MongoDB driver

# Storage
boto3==1.34.10  # AWS S3
minio==7.2.0    # MinIO client

# URL & Domain
urllib3==2.1.0
tldextract==5.1.1
reppy==0.4.14  # Robots.txt parser

# Bloom Filter
pybloom-live==4.0.0

# Monitoring
prometheus-client==0.19.0

# Utilities
python-dotenv==1.0.0
pydantic==2.5.3
pydantic-settings==2.1.0

# Testing
pytest==7.4.3
pytest-asyncio==0.21.1
```

---

## Core Component Implementations

### 1. Configuration (`crawler/config.py`)

```python
from pydantic_settings import BaseSettings
from pydantic import Field
from typing import Optional


class CrawlerConfig(BaseSettings):
    """Main configuration for the crawler system."""

    # Redis Configuration
    redis_host: str = Field(default="localhost", env="REDIS_HOST")
    redis_port: int = Field(default=6379, env="REDIS_PORT")
    redis_password: Optional[str] = Field(default=None, env="REDIS_PASSWORD")
    redis_db: int = Field(default=0, env="REDIS_DB")

    # PostgreSQL Configuration
    postgres_host: str = Field(default="localhost", env="POSTGRES_HOST")
    postgres_port: int = Field(default=5432, env="POSTGRES_PORT")
    postgres_user: str = Field(default="crawler", env="POSTGRES_USER")
    postgres_password: str = Field(default="", env="POSTGRES_PASSWORD")
    postgres_database: str = Field(default="crawler_db", env="POSTGRES_DATABASE")

    # MongoDB Configuration
    mongo_host: str = Field(default="localhost", env="MONGO_HOST")
    mongo_port: int = Field(default=27017, env="MONGO_PORT")
    mongo_database: str = Field(default="crawler_metadata", env="MONGO_DATABASE")

    # S3/MinIO Configuration
    s3_endpoint: str = Field(default="http://localhost:9000", env="S3_ENDPOINT")
    s3_access_key: str = Field(default="minioadmin", env="S3_ACCESS_KEY")
    s3_secret_key: str = Field(default="minioadmin", env="S3_SECRET_KEY")
    s3_bucket: str = Field(default="crawled-content", env="S3_BUCKET")

    # Crawler Configuration
    max_depth: int = Field(default=3, env="MAX_DEPTH")
    max_concurrent_requests: int = Field(default=100, env="MAX_CONCURRENT_REQUESTS")
    request_timeout: int = Field(default=30, env="REQUEST_TIMEOUT")
    max_retries: int = Field(default=3, env="MAX_RETRIES")

    # Politeness Configuration
    default_crawl_delay: float = Field(default=1.0, env="DEFAULT_CRAWL_DELAY")
    respect_robots_txt: bool = Field(default=True, env="RESPECT_ROBOTS_TXT")
    user_agent: str = Field(
        default="ScalableCrawler/1.0 (+https://example.com/bot)",
        env="USER_AGENT"
    )

    # Deduplication Configuration
    bloom_filter_capacity: int = Field(default=100_000_000, env="BLOOM_FILTER_CAPACITY")
    bloom_filter_error_rate: float = Field(default=0.001, env="BLOOM_FILTER_ERROR_RATE")

    # Worker Configuration
    worker_count: int = Field(default=10, env="WORKER_COUNT")

    class Config:
        env_file = ".env"
        case_sensitive = False


config = CrawlerConfig()
```

---

### 2. URL Frontier (`crawler/frontier/url_frontier.py`)

```python
import asyncio
import hashlib
import time
from typing import Optional, List, Dict
from urllib.parse import urlparse
import redis.asyncio as aioredis
from pybloom_live import BloomFilter

from crawler.config import config
from crawler.common.utils import normalize_url


class URLFrontier:
    """
    Manages the frontier of URLs to be crawled.

    Features:
    - Priority-based URL selection
    - Deduplication using Bloom filter + Redis
    - Per-domain politeness enforcement
    - URL normalization
    """

    def __init__(self):
        self.redis: Optional[aioredis.Redis] = None
        self.bloom_filter = BloomFilter(
            capacity=config.bloom_filter_capacity,
            error_rate=config.bloom_filter_error_rate
        )

    async def initialize(self):
        """Initialize Redis connection."""
        self.redis = await aioredis.from_url(
            f"redis://{config.redis_host}:{config.redis_port}/{config.redis_db}",
            password=config.redis_password,
            encoding="utf-8",
            decode_responses=True
        )

    async def close(self):
        """Close Redis connection."""
        if self.redis:
            await self.redis.close()

    def _hash_url(self, url: str) -> str:
        """Generate SHA-256 hash of URL."""
        return hashlib.sha256(url.encode()).hexdigest()

    async def add_url(
        self,
        url: str,
        priority: int = 0,
        depth: int = 0,
        parent_url: Optional[str] = None
    ) -> bool:
        """
        Add a URL to the frontier.

        Args:
            url: The URL to add
            priority: Priority level (higher = more important)
            depth: Crawl depth from seed URL
            parent_url: The URL where this was discovered

        Returns:
            True if URL was added, False if already seen
        """
        # Normalize URL
        normalized_url = normalize_url(url)
        if not normalized_url:
            return False

        url_hash = self._hash_url(normalized_url)

        # Check Bloom filter first (fast)
        if url_hash in self.bloom_filter:
            # Double-check with Redis (definitive)
            is_visited = await self.redis.sismember("visited:urls", url_hash)
            if is_visited:
                return False

        # Check max depth
        if depth > config.max_depth:
            return False

        # Add to Bloom filter
        self.bloom_filter.add(url_hash)

        # Extract domain for politeness tracking
        parsed = urlparse(normalized_url)
        domain = parsed.netloc

        # Store URL metadata
        url_metadata = {
            "url": normalized_url,
            "url_hash": url_hash,
            "domain": domain,
            "depth": depth,
            "parent_url": parent_url or "",
            "discovered_at": time.time()
        }

        await self.redis.hset(
            f"url:metadata:{url_hash}",
            mapping=url_metadata
        )

        # Add to priority queue
        # Score = timestamp + (priority * 1000000) for priority ordering
        score = time.time() + (priority * 1_000_000)
        await self.redis.zadd(
            f"frontier:priority:{priority}",
            {url_hash: score}
        )

        return True

    async def get_next_url(self) -> Optional[Dict]:
        """
        Get the next URL to crawl, respecting politeness rules.

        Returns:
            Dict with URL metadata or None if no URL available
        """
        # Try priority levels from high to low
        for priority in range(10, -1, -1):
            # Get URLs from this priority level
            url_hashes = await self.redis.zrange(
                f"frontier:priority:{priority}",
                0,
                99  # Get batch of 100 URLs
            )

            if not url_hashes:
                continue

            # Find a URL whose domain is ready to be crawled
            for url_hash in url_hashes:
                # Get URL metadata
                metadata = await self.redis.hgetall(f"url:metadata:{url_hash}")
                if not metadata:
                    # Cleanup: remove orphaned entry
                    await self.redis.zrem(
                        f"frontier:priority:{priority}",
                        url_hash
                    )
                    continue

                domain = metadata["domain"]

                # Check if domain is ready (politeness)
                last_access_str = await self.redis.hget("domain:last_access", domain)

                if last_access_str:
                    last_access = float(last_access_str)
                    elapsed = time.time() - last_access

                    # Get domain-specific crawl delay
                    crawl_delay_str = await self.redis.hget("domain:crawl_delay", domain)
                    crawl_delay = float(crawl_delay_str) if crawl_delay_str else config.default_crawl_delay

                    if elapsed < crawl_delay:
                        # Domain not ready yet
                        continue

                # Domain is ready! Remove from queue and mark as accessed
                await self.redis.zrem(f"frontier:priority:{priority}", url_hash)
                await self.redis.hset("domain:last_access", domain, time.time())

                return metadata

        return None

    async def mark_visited(self, url: str):
        """Mark a URL as visited."""
        normalized_url = normalize_url(url)
        url_hash = self._hash_url(normalized_url)
        await self.redis.sadd("visited:urls", url_hash)

    async def mark_failed(self, url: str, error_message: str):
        """Mark a URL as failed."""
        normalized_url = normalize_url(url)
        url_hash = self._hash_url(normalized_url)

        # Store failure info
        await self.redis.hset(
            f"url:failed:{url_hash}",
            mapping={
                "url": normalized_url,
                "error": error_message,
                "failed_at": time.time()
            }
        )

        # Still mark as visited to avoid retrying immediately
        await self.mark_visited(url)

    async def set_domain_crawl_delay(self, domain: str, delay_seconds: float):
        """Set custom crawl delay for a domain (from robots.txt)."""
        await self.redis.hset("domain:crawl_delay", domain, delay_seconds)

    async def get_frontier_size(self) -> Dict[str, int]:
        """Get frontier statistics."""
        stats = {}
        total = 0

        for priority in range(11):
            count = await self.redis.zcard(f"frontier:priority:{priority}")
            stats[f"priority_{priority}"] = count
            total += count

        stats["total"] = total
        stats["visited"] = await self.redis.scard("visited:urls")

        return stats
```

---

### 3. Fetcher (`crawler/workers/fetcher.py`)

```python
import asyncio
import time
from typing import Optional, Dict
import aiohttp
from aiohttp import ClientTimeout, ClientError
from urllib.parse import urlparse

from crawler.config import config
from crawler.common.metrics import metrics


class FetchResult:
    """Result of a fetch operation."""

    def __init__(
        self,
        url: str,
        status_code: int,
        content: Optional[bytes] = None,
        headers: Optional[Dict] = None,
        error: Optional[str] = None,
        response_time_ms: Optional[int] = None
    ):
        self.url = url
        self.status_code = status_code
        self.content = content
        self.headers = headers or {}
        self.error = error
        self.response_time_ms = response_time_ms

    @property
    def is_success(self) -> bool:
        return 200 <= self.status_code < 300

    @property
    def content_type(self) -> Optional[str]:
        return self.headers.get("Content-Type", "").split(";")[0].strip()

    @property
    def is_html(self) -> bool:
        return "text/html" in self.content_type.lower() if self.content_type else False


class Fetcher:
    """
    HTTP fetcher with retries, timeouts, and connection pooling.
    """

    def __init__(self):
        self.session: Optional[aiohttp.ClientSession] = None
        self.timeout = ClientTimeout(total=config.request_timeout)

    async def initialize(self):
        """Initialize aiohttp session with connection pooling."""
        connector = aiohttp.TCPConnector(
            limit=config.max_concurrent_requests,
            limit_per_host=10,  # Max 10 concurrent requests per host
            ttl_dns_cache=3600,  # DNS cache for 1 hour
            enable_cleanup_closed=True
        )

        self.session = aiohttp.ClientSession(
            connector=connector,
            timeout=self.timeout,
            headers={"User-Agent": config.user_agent}
        )

    async def close(self):
        """Close aiohttp session."""
        if self.session:
            await self.session.close()

    async def fetch(self, url: str) -> FetchResult:
        """
        Fetch a URL with retries and exponential backoff.

        Args:
            url: The URL to fetch

        Returns:
            FetchResult object
        """
        start_time = time.time()
        last_error = None

        for attempt in range(config.max_retries):
            try:
                async with self.session.get(url, allow_redirects=True) as response:
                    # Read content
                    content = await response.read()

                    # Calculate response time
                    response_time_ms = int((time.time() - start_time) * 1000)

                    # Record metrics
                    domain = urlparse(url).netloc
                    metrics.record_fetch(
                        domain=domain,
                        status_code=response.status,
                        response_time_ms=response_time_ms
                    )

                    return FetchResult(
                        url=str(response.url),  # Final URL after redirects
                        status_code=response.status,
                        content=content,
                        headers=dict(response.headers),
                        response_time_ms=response_time_ms
                    )

            except asyncio.TimeoutError:
                last_error = "Request timeout"
                metrics.record_error(urlparse(url).netloc, "timeout")

            except ClientError as e:
                last_error = f"Client error: {str(e)}"
                metrics.record_error(urlparse(url).netloc, "client_error")

            except Exception as e:
                last_error = f"Unexpected error: {str(e)}"
                metrics.record_error(urlparse(url).netloc, "unknown_error")

            # Exponential backoff before retry
            if attempt < config.max_retries - 1:
                wait_time = 2 ** attempt  # 1s, 2s, 4s
                await asyncio.sleep(wait_time)

        # All retries failed
        return FetchResult(
            url=url,
            status_code=0,
            error=last_error
        )
```

---

### 4. Parser (`crawler/workers/parser.py`)

```python
from typing import List, Dict, Optional, Set
from urllib.parse import urljoin, urlparse
from lxml import html, etree
import re


class ParsedPage:
    """Represents a parsed HTML page."""

    def __init__(self):
        self.title: Optional[str] = None
        self.description: Optional[str] = None
        self.keywords: List[str] = []
        self.headings: Dict[str, List[str]] = {
            "h1": [], "h2": [], "h3": [], "h4": [], "h5": [], "h6": []
        }
        self.links: List[Dict] = []
        self.images: List[Dict] = []
        self.text_content: str = ""
        self.language: Optional[str] = None
        self.canonical_url: Optional[str] = None


class Parser:
    """
    HTML parser for extracting content and links.
    """

    def __init__(self):
        self.link_pattern = re.compile(r'^https?://', re.IGNORECASE)

    def parse(self, html_content: bytes, base_url: str) -> ParsedPage:
        """
        Parse HTML content and extract structured data.

        Args:
            html_content: Raw HTML bytes
            base_url: Base URL for resolving relative links

        Returns:
            ParsedPage object
        """
        page = ParsedPage()

        try:
            # Parse HTML
            tree = html.fromstring(html_content)

            # Extract metadata
            page.title = self._extract_title(tree)
            page.description = self._extract_meta(tree, "description")
            page.keywords = self._extract_keywords(tree)
            page.language = self._extract_language(tree)
            page.canonical_url = self._extract_canonical(tree, base_url)

            # Extract headings
            for level in ["h1", "h2", "h3", "h4", "h5", "h6"]:
                page.headings[level] = self._extract_headings(tree, level)

            # Extract links
            page.links = self._extract_links(tree, base_url)

            # Extract images
            page.images = self._extract_images(tree, base_url)

            # Extract text content
            page.text_content = self._extract_text(tree)

        except Exception as e:
            # Log parsing error but return partial data
            print(f"Parsing error: {e}")

        return page

    def _extract_title(self, tree) -> Optional[str]:
        """Extract page title."""
        title_elements = tree.xpath("//title/text()")
        return title_elements[0].strip() if title_elements else None

    def _extract_meta(self, tree, name: str) -> Optional[str]:
        """Extract meta tag content."""
        meta = tree.xpath(f"//meta[@name='{name}']/@content")
        if not meta:
            meta = tree.xpath(f"//meta[@property='og:{name}']/@content")
        return meta[0].strip() if meta else None

    def _extract_keywords(self, tree) -> List[str]:
        """Extract keywords from meta tags."""
        keywords_str = self._extract_meta(tree, "keywords")
        if keywords_str:
            return [kw.strip() for kw in keywords_str.split(",")]
        return []

    def _extract_language(self, tree) -> Optional[str]:
        """Extract page language."""
        lang = tree.xpath("//html/@lang")
        return lang[0] if lang else None

    def _extract_canonical(self, tree, base_url: str) -> Optional[str]:
        """Extract canonical URL."""
        canonical = tree.xpath("//link[@rel='canonical']/@href")
        if canonical:
            return urljoin(base_url, canonical[0])
        return None

    def _extract_headings(self, tree, level: str) -> List[str]:
        """Extract headings of specific level."""
        headings = tree.xpath(f"//{level}//text()")
        return [h.strip() for h in headings if h.strip()]

    def _extract_links(self, tree, base_url: str) -> List[Dict]:
        """Extract all links with metadata."""
        links = []
        seen_urls: Set[str] = set()

        for anchor in tree.xpath("//a[@href]"):
            href = anchor.get("href", "").strip()
            if not href or href.startswith("#"):
                continue

            # Resolve relative URLs
            absolute_url = urljoin(base_url, href)

            # Skip non-HTTP(S) links
            if not self.link_pattern.match(absolute_url):
                continue

            # Deduplicate
            if absolute_url in seen_urls:
                continue
            seen_urls.add(absolute_url)

            # Extract link metadata
            link_data = {
                "url": absolute_url,
                "anchor_text": "".join(anchor.xpath(".//text()")).strip(),
                "rel": anchor.get("rel", ""),
                "title": anchor.get("title", "")
            }

            links.append(link_data)

        return links

    def _extract_images(self, tree, base_url: str) -> List[Dict]:
        """Extract all images with metadata."""
        images = []

        for img in tree.xpath("//img[@src]"):
            src = img.get("src", "").strip()
            if not src:
                continue

            # Resolve relative URLs
            absolute_url = urljoin(base_url, src)

            image_data = {
                "src": absolute_url,
                "alt": img.get("alt", ""),
                "title": img.get("title", ""),
                "width": img.get("width", ""),
                "height": img.get("height", "")
            }

            images.append(image_data)

        return images

    def _extract_text(self, tree) -> str:
        """Extract visible text content."""
        # Remove script and style elements
        for element in tree.xpath("//script | //style | //noscript"):
            element.getparent().remove(element)

        # Get all text
        text = "".join(tree.xpath("//text()"))

        # Clean up whitespace
        text = re.sub(r'\s+', ' ', text).strip()

        return text
```

---

### 5. Worker (`crawler/workers/worker.py`)

```python
import asyncio
from typing import Optional
import logging

from crawler.frontier.url_frontier import URLFrontier
from crawler.workers.fetcher import Fetcher
from crawler.workers.parser import Parser
from crawler.storage.content_store import ContentStore
from crawler.storage.metadata_store import MetadataStore
from crawler.common.robots import RobotsManager
from crawler.config import config


logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)


class CrawlerWorker:
    """
    Main crawler worker that orchestrates fetching, parsing, and storage.
    """

    def __init__(self, worker_id: int):
        self.worker_id = worker_id
        self.frontier = URLFrontier()
        self.fetcher = Fetcher()
        self.parser = Parser()
        self.content_store = ContentStore()
        self.metadata_store = MetadataStore()
        self.robots_manager = RobotsManager()
        self.running = False

    async def initialize(self):
        """Initialize all components."""
        logger.info(f"Worker {self.worker_id} initializing...")
        await self.frontier.initialize()
        await self.fetcher.initialize()
        await self.content_store.initialize()
        await self.metadata_store.initialize()
        await self.robots_manager.initialize()
        logger.info(f"Worker {self.worker_id} initialized")

    async def shutdown(self):
        """Shutdown all components."""
        logger.info(f"Worker {self.worker_id} shutting down...")
        self.running = False
        await self.frontier.close()
        await self.fetcher.close()
        await self.content_store.close()
        await self.metadata_store.close()
        await self.robots_manager.close()
        logger.info(f"Worker {self.worker_id} shutdown complete")

    async def run(self):
        """Main worker loop."""
        self.running = True
        logger.info(f"Worker {self.worker_id} starting main loop...")

        while self.running:
            try:
                # Get next URL from frontier
                url_metadata = await self.frontier.get_next_url()

                if not url_metadata:
                    # No URLs available, wait a bit
                    await asyncio.sleep(1)
                    continue

                url = url_metadata["url"]
                depth = int(url_metadata["depth"])

                logger.info(f"Worker {self.worker_id} crawling: {url}")

                # Check robots.txt
                if config.respect_robots_txt:
                    allowed = await self.robots_manager.is_allowed(url, config.user_agent)
                    if not allowed:
                        logger.info(f"Blocked by robots.txt: {url}")
                        await self.frontier.mark_visited(url)
                        continue

                    # Update crawl delay from robots.txt
                    domain = url_metadata["domain"]
                    crawl_delay = await self.robots_manager.get_crawl_delay(domain, config.user_agent)
                    if crawl_delay:
                        await self.frontier.set_domain_crawl_delay(domain, crawl_delay)

                # Fetch the page
                result = await self.fetcher.fetch(url)

                if not result.is_success:
                    logger.warning(f"Failed to fetch {url}: {result.error}")
                    await self.frontier.mark_failed(url, result.error or f"HTTP {result.status_code}")
                    continue

                # Check if HTML
                if not result.is_html:
                    logger.info(f"Non-HTML content: {url} ({result.content_type})")
                    # Still store non-HTML content
                    await self.content_store.store_content(url, result.content, result.content_type)
                    await self.frontier.mark_visited(url)
                    continue

                # Parse HTML
                parsed_page = self.parser.parse(result.content, url)

                # Store raw HTML
                await self.content_store.store_content(url, result.content, "text/html")

                # Store extracted metadata
                await self.metadata_store.store_metadata(url, parsed_page, result)

                # Mark as visited
                await self.frontier.mark_visited(url)

                # Extract and add new URLs to frontier
                if depth < config.max_depth:
                    new_urls_count = 0
                    for link in parsed_page.links:
                        added = await self.frontier.add_url(
                            url=link["url"],
                            priority=0,
                            depth=depth + 1,
                            parent_url=url
                        )
                        if added:
                            new_urls_count += 1

                    logger.info(f"Added {new_urls_count} new URLs from {url}")

                logger.info(f"Worker {self.worker_id} completed: {url}")

            except Exception as e:
                logger.error(f"Worker {self.worker_id} error: {e}", exc_info=True)
                await asyncio.sleep(1)

    async def start(self):
        """Start the worker."""
        await self.initialize()
        await self.run()
        await self.shutdown()


async def main():
    """Run multiple workers."""
    workers = []

    for i in range(config.worker_count):
        worker = CrawlerWorker(worker_id=i)
        workers.append(worker)

    # Run all workers concurrently
    await asyncio.gather(*[worker.start() for worker in workers])


if __name__ == "__main__":
    asyncio.run(main())
```

---

### 6. Content Store (`crawler/storage/content_store.py`)

```python
import gzip
import hashlib
from datetime import datetime
from typing import Optional
from minio import Minio
from minio.error import S3Error
import logging

from crawler.config import config


logger = logging.getLogger(__name__)


class ContentStore:
    """
    Stores raw HTML and binary content in S3/MinIO.
    """

    def __init__(self):
        self.client: Optional[Minio] = None
        self.bucket_name = config.s3_bucket

    async def initialize(self):
        """Initialize MinIO client."""
        # Remove http:// or https:// from endpoint
        endpoint = config.s3_endpoint.replace("http://", "").replace("https://", "")
        secure = config.s3_endpoint.startswith("https://")

        self.client = Minio(
            endpoint,
            access_key=config.s3_access_key,
            secret_key=config.s3_secret_key,
            secure=secure
        )

        # Ensure bucket exists
        try:
            if not self.client.bucket_exists(self.bucket_name):
                self.client.make_bucket(self.bucket_name)
                logger.info(f"Created bucket: {self.bucket_name}")
        except S3Error as e:
            logger.error(f"Error creating bucket: {e}")

    async def close(self):
        """Cleanup resources."""
        pass  # MinIO client doesn't need explicit cleanup

    def _generate_object_key(self, url: str, content_type: str) -> str:
        """
        Generate S3 object key from URL.

        Format: {type}/{domain}/{year}/{month}/{day}/{url_hash}.{ext}
        """
        url_hash = hashlib.sha256(url.encode()).hexdigest()
        now = datetime.utcnow()

        # Determine type and extension
        if "text/html" in content_type:
            type_prefix = "html"
            ext = "html.gz"
        elif "image/" in content_type:
            type_prefix = "binary/images"
            ext = content_type.split("/")[1]
        elif "application/pdf" in content_type:
            type_prefix = "binary/pdfs"
            ext = "pdf"
        else:
            type_prefix = "binary/other"
            ext = "bin"

        # Extract domain from URL
        from urllib.parse import urlparse
        domain = urlparse(url).netloc

        key = f"{type_prefix}/{domain}/{now.year}/{now.month:02d}/{now.day:02d}/{url_hash}.{ext}"
        return key

    async def store_content(self, url: str, content: bytes, content_type: str) -> str:
        """
        Store content in S3/MinIO.

        Args:
            url: The URL of the content
            content: Raw content bytes
            content_type: MIME type

        Returns:
            S3 object key
        """
        object_key = self._generate_object_key(url, content_type)

        try:
            # Compress HTML content
            if "text/html" in content_type:
                content = gzip.compress(content)

            # Upload to S3
            from io import BytesIO
            self.client.put_object(
                self.bucket_name,
                object_key,
                BytesIO(content),
                length=len(content),
                content_type=content_type
            )

            logger.debug(f"Stored content: {object_key}")
            return object_key

        except S3Error as e:
            logger.error(f"Error storing content for {url}: {e}")
            raise

    async def get_content(self, object_key: str) -> Optional[bytes]:
        """
        Retrieve content from S3/MinIO.

        Args:
            object_key: S3 object key

        Returns:
            Content bytes or None if not found
        """
        try:
            response = self.client.get_object(self.bucket_name, object_key)
            content = response.read()
            response.close()
            response.release_conn()

            # Decompress if gzipped
            if object_key.endswith(".gz"):
                content = gzip.decompress(content)

            return content

        except S3Error as e:
            logger.error(f"Error retrieving content {object_key}: {e}")
            return None
```

---

### 7. Metadata Store (`crawler/storage/metadata_store.py`)

```python
from typing import Optional, Dict
from motor.motor_asyncio import AsyncIOMotorClient
from datetime import datetime
import logging

from crawler.config import config
from crawler.workers.parser import ParsedPage
from crawler.workers.fetcher import FetchResult


logger = logging.getLogger(__name__)


class MetadataStore:
    """
    Stores extracted metadata in MongoDB.
    """

    def __init__(self):
        self.client: Optional[AsyncIOMotorClient] = None
        self.db = None
        self.collection = None

    async def initialize(self):
        """Initialize MongoDB connection."""
        connection_string = f"mongodb://{config.mongo_host}:{config.mongo_port}"
        self.client = AsyncIOMotorClient(connection_string)
        self.db = self.client[config.mongo_database]
        self.collection = self.db["extracted_data"]

        # Create indexes
        await self.collection.create_index("url_hash", unique=True)
        await self.collection.create_index([("domain", 1), ("crawled_at", -1)])
        await self.collection.create_index("crawled_at")

        logger.info("MongoDB initialized")

    async def close(self):
        """Close MongoDB connection."""
        if self.client:
            self.client.close()

    async def store_metadata(
        self,
        url: str,
        parsed_page: ParsedPage,
        fetch_result: FetchResult
    ) -> bool:
        """
        Store extracted metadata.

        Args:
            url: The URL
            parsed_page: Parsed page data
            fetch_result: Fetch result with HTTP metadata

        Returns:
            True if stored successfully
        """
        import hashlib
        from urllib.parse import urlparse

        url_hash = hashlib.sha256(url.encode()).hexdigest()
        domain = urlparse(url).netloc

        document = {
            "url": url,
            "url_hash": url_hash,
            "domain": domain,
            "crawled_at": datetime.utcnow(),

            # HTTP metadata
            "http_status": fetch_result.status_code,
            "response_time_ms": fetch_result.response_time_ms,
            "content_type": fetch_result.content_type,

            # Extracted content
            "title": parsed_page.title,
            "description": parsed_page.description,
            "keywords": parsed_page.keywords,
            "language": parsed_page.language,
            "canonical_url": parsed_page.canonical_url,
            "headings": parsed_page.headings,
            "links": parsed_page.links,
            "images": parsed_page.images,
            "text_content": parsed_page.text_content[:10000],  # Limit to 10K chars
        }

        try:
            # Upsert document
            await self.collection.update_one(
                {"url_hash": url_hash},
                {"$set": document},
                upsert=True
            )

            logger.debug(f"Stored metadata for: {url}")
            return True

        except Exception as e:
            logger.error(f"Error storing metadata for {url}: {e}")
            return False

    async def get_metadata(self, url: str) -> Optional[Dict]:
        """
        Retrieve metadata for a URL.

        Args:
            url: The URL

        Returns:
            Metadata dict or None if not found
        """
        import hashlib
        url_hash = hashlib.sha256(url.encode()).hexdigest()

        document = await self.collection.find_one({"url_hash": url_hash})
        return document
```

---

### 8. Robots.txt Manager (`crawler/common/robots.py`)

```python
from typing import Optional, Dict
from urllib.parse import urlparse
from urllib.robotparser import RobotFileParser
import redis.asyncio as aioredis
import logging
import aiohttp

from crawler.config import config


logger = logging.getLogger(__name__)


class RobotsManager:
    """
    Manages robots.txt files with caching.
    """

    def __init__(self):
        self.redis: Optional[aioredis.Redis] = None
        self.cache_ttl = 86400  # 24 hours
        self.session: Optional[aiohttp.ClientSession] = None

    async def initialize(self):
        """Initialize Redis connection and HTTP session."""
        self.redis = await aioredis.from_url(
            f"redis://{config.redis_host}:{config.redis_port}/{config.redis_db}",
            password=config.redis_password,
            encoding="utf-8",
            decode_responses=True
        )

        self.session = aiohttp.ClientSession(
            headers={"User-Agent": config.user_agent}
        )

    async def close(self):
        """Close connections."""
        if self.redis:
            await self.redis.close()
        if self.session:
            await self.session.close()

    def _get_robots_url(self, url: str) -> str:
        """Get robots.txt URL for a given URL."""
        parsed = urlparse(url)
        return f"{parsed.scheme}://{parsed.netloc}/robots.txt"

    async def _fetch_robots_txt(self, robots_url: str) -> Optional[str]:
        """Fetch robots.txt content."""
        try:
            async with self.session.get(robots_url, timeout=aiohttp.ClientTimeout(total=10)) as response:
                if response.status == 200:
                    return await response.text()
                else:
                    return None
        except Exception as e:
            logger.warning(f"Error fetching {robots_url}: {e}")
            return None

    async def _get_robots_txt(self, domain: str) -> Optional[str]:
        """Get robots.txt content with caching."""
        # Check cache first
        cache_key = f"robots:txt:{domain}"
        cached = await self.redis.get(cache_key)

        if cached:
            return cached if cached != "NONE" else None

        # Fetch robots.txt
        robots_url = f"https://{domain}/robots.txt"
        content = await self._fetch_robots_txt(robots_url)

        # Cache result (even if None)
        await self.redis.setex(
            cache_key,
            self.cache_ttl,
            content if content else "NONE"
        )

        return content

    async def is_allowed(self, url: str, user_agent: str) -> bool:
        """
        Check if URL is allowed to be crawled.

        Args:
            url: The URL to check
            user_agent: User agent string

        Returns:
            True if allowed, False otherwise
        """
        parsed = urlparse(url)
        domain = parsed.netloc

        # Get robots.txt
        robots_content = await self._get_robots_txt(domain)

        if not robots_content:
            # No robots.txt = allowed
            return True

        # Parse robots.txt
        rp = RobotFileParser()
        rp.parse(robots_content.splitlines())

        return rp.can_fetch(user_agent, url)

    async def get_crawl_delay(self, domain: str, user_agent: str) -> Optional[float]:
        """
        Get crawl delay from robots.txt.

        Args:
            domain: The domain
            user_agent: User agent string

        Returns:
            Crawl delay in seconds or None
        """
        robots_content = await self._get_robots_txt(domain)

        if not robots_content:
            return None

        # Parse robots.txt
        rp = RobotFileParser()
        rp.parse(robots_content.splitlines())

        return rp.crawl_delay(user_agent)
```

---

### 9. Utilities (`crawler/common/utils.py`)

```python
from typing import Optional
from urllib.parse import urlparse, urlunparse, parse_qs, urlencode
import re


def normalize_url(url: str) -> Optional[str]:
    """
    Normalize URL for deduplication.

    - Convert to lowercase (domain only)
    - Remove fragments (#)
    - Sort query parameters
    - Remove default ports
    - Remove trailing slashes

    Args:
        url: Raw URL

    Returns:
        Normalized URL or None if invalid
    """
    try:
        # Parse URL
        parsed = urlparse(url.strip())

        # Must have scheme and netloc
        if not parsed.scheme or not parsed.netloc:
            return None

        # Only HTTP(S)
        if parsed.scheme not in ("http", "https"):
            return None

        # Lowercase domain
        netloc = parsed.netloc.lower()

        # Remove default ports
        if netloc.endswith(":80") and parsed.scheme == "http":
            netloc = netloc[:-3]
        elif netloc.endswith(":443") and parsed.scheme == "https":
            netloc = netloc[:-4]

        # Sort query parameters
        query_params = parse_qs(parsed.query, keep_blank_values=True)
        sorted_query = urlencode(sorted(query_params.items()), doseq=True)

        # Remove trailing slash from path (unless it's just "/")
        path = parsed.path
        if path.endswith("/") and len(path) > 1:
            path = path[:-1]

        # Reconstruct URL without fragment
        normalized = urlunparse((
            parsed.scheme,
            netloc,
            path,
            parsed.params,
            sorted_query,
            ""  # No fragment
        ))

        return normalized

    except Exception:
        return None


def is_valid_url(url: str) -> bool:
    """Check if URL is valid."""
    if not url:
        return False

    # Basic URL pattern
    pattern = re.compile(
        r'^https?://'  # http:// or https://
        r'(?:(?:[A-Z0-9](?:[A-Z0-9-]{0,61}[A-Z0-9])?\.)+[A-Z]{2,6}\.?|'  # domain...
        r'localhost|'  # localhost...
        r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})'  # ...or ip
        r'(?::\d+)?'  # optional port
        r'(?:/?|[/?]\S+)$', re.IGNORECASE)

    return bool(pattern.match(url))


def extract_domain(url: str) -> Optional[str]:
    """Extract domain from URL."""
    try:
        parsed = urlparse(url)
        return parsed.netloc
    except:
        return None
```

---

### 10. Metrics (`crawler/common/metrics.py`)

```python
from prometheus_client import Counter, Histogram, Gauge
from typing import Dict


# Define Prometheus metrics
urls_crawled = Counter(
    'crawler_urls_crawled_total',
    'Total number of URLs crawled',
    ['domain', 'status']
)

http_requests = Counter(
    'crawler_http_requests_total',
    'Total HTTP requests',
    ['domain', 'status_code']
)

http_errors = Counter(
    'crawler_http_errors_total',
    'Total HTTP errors',
    ['domain', 'error_type']
)

response_time = Histogram(
    'crawler_response_time_seconds',
    'HTTP response time',
    ['domain'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0]
)

frontier_size = Gauge(
    'crawler_frontier_size',
    'Number of URLs in frontier',
    ['priority']
)

visited_urls = Counter(
    'crawler_visited_urls_total',
    'Total visited URLs'
)


class MetricsCollector:
    """Metrics collector for the crawler."""

    def record_fetch(self, domain: str, status_code: int, response_time_ms: int):
        """Record a fetch operation."""
        http_requests.labels(domain=domain, status_code=status_code).inc()
        response_time.labels(domain=domain).observe(response_time_ms / 1000.0)

        if 200 <= status_code < 300:
            urls_crawled.labels(domain=domain, status='success').inc()
        else:
            urls_crawled.labels(domain=domain, status='error').inc()

    def record_error(self, domain: str, error_type: str):
        """Record an error."""
        http_errors.labels(domain=domain, error_type=error_type).inc()

    def update_frontier_size(self, priority: int, size: int):
        """Update frontier size metric."""
        frontier_size.labels(priority=priority).set(size)

    def record_visit(self):
        """Record a visited URL."""
        visited_urls.inc()


metrics = MetricsCollector()
```

---

## Deployment & Scaling

### Docker Compose (`docker-compose.yml`)

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes
    networks:
      - crawler-network

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_USER: crawler
      POSTGRES_PASSWORD: crawlerpass
      POSTGRES_DB: crawler_db
    ports:
      - "5432:5432"
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - crawler-network

  mongodb:
    image: mongo:7
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    networks:
      - crawler-network

  minio:
    image: minio/minio:latest
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: minioadmin
    volumes:
      - minio-data:/data
    networks:
      - crawler-network

  frontier-service:
    build: .
    command: python -m crawler.api.app
    environment:
      - REDIS_HOST=redis
      - POSTGRES_HOST=postgres
      - POSTGRES_PASSWORD=crawlerpass
    depends_on:
      - redis
      - postgres
    ports:
      - "8000:8000"
    networks:
      - crawler-network

  crawler-worker:
    build: .
    command: python -m crawler.workers.worker
    environment:
      - REDIS_HOST=redis
      - POSTGRES_HOST=postgres
      - POSTGRES_PASSWORD=crawlerpass
      - MONGO_HOST=mongodb
      - S3_ENDPOINT=http://minio:9000
    depends_on:
      - redis
      - postgres
      - mongodb
      - minio
    deploy:
      replicas: 3
    networks:
      - crawler-network

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    networks:
      - crawler-network

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana
    networks:
      - crawler-network

volumes:
  redis-data:
  postgres-data:
  mongo-data:
  minio-data:
  prometheus-data:
  grafana-data:

networks:
  crawler-network:
    driver: bridge
```

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY crawler/ ./crawler/

# Create non-root user
RUN useradd -m -u 1000 crawler && chown -R crawler:crawler /app
USER crawler

# Default command
CMD ["python", "-m", "crawler.workers.worker"]
```

---

## Performance Optimization

### 1. **Scaling Strategies**

**Horizontal Scaling**:
```bash
# Scale workers with Docker Compose
docker-compose up -d --scale crawler-worker=10

# Scale with Kubernetes
kubectl scale deployment crawler-worker --replicas=50
```

**Vertical Scaling**:
- Increase worker memory for larger Bloom filters
- More CPU cores for parsing-heavy workloads
- Faster network for high-throughput scenarios

### 2. **Performance Tuning**

**Connection Pooling**:
```python
# Tune aiohttp connector
connector = aiohttp.TCPConnector(
    limit=200,              # Total connection limit
    limit_per_host=20,      # Per-host limit
    ttl_dns_cache=3600,     # DNS cache TTL
    enable_cleanup_closed=True
)
```

**Batch Processing**:
```python
# Batch URL additions to frontier
async def add_urls_batch(urls: List[str]):
    pipeline = redis.pipeline()
    for url in urls:
        # Add to pipeline
        pass
    await pipeline.execute()
```

**Caching Strategy**:
- DNS cache: 1 hour TTL
- Robots.txt cache: 24 hours TTL
- Bloom filter: In-memory for fast lookups
- URL metadata: Redis with 7-day TTL

### 3. **Monitoring Dashboards**

**Key Metrics to Track**:
- URLs/second throughput
- Queue depth and processing lag
- Error rates by domain and type
- Response time percentiles
- Worker CPU/memory utilization
- Storage usage and growth rate

**Grafana Dashboard Panels**:
1. Throughput (URLs/sec)
2. Queue Depth Over Time
3. Error Rate by Type
4. Response Time Histogram
5. Worker Health Status
6. Storage Usage

---

## Scalability Benchmarks

### Expected Performance

| Scale | Workers | URLs/sec | Queue Size | Daily Volume |
|-------|---------|----------|------------|--------------|
| Small | 10 | 100 | 100K | 8.6M |
| Medium | 50 | 500 | 1M | 43M |
| Large | 200 | 2000 | 10M | 173M |
| X-Large | 500 | 5000 | 50M | 432M |

### Resource Requirements

**Small Scale** (10 workers):
- Workers: 10 instances × 2 CPU × 4GB RAM
- Redis: 1 instance × 8GB RAM
- PostgreSQL: 1 instance × 4 CPU × 16GB RAM
- MongoDB: 1 instance × 2 CPU × 8GB RAM
- Storage: 1TB S3

**Large Scale** (200 workers):
- Workers: 200 instances × 2 CPU × 4GB RAM
- Redis: 3-node cluster × 64GB RAM each
- PostgreSQL: 16 shards × 8 CPU × 32GB RAM each
- MongoDB: 5-node replica set × 16GB RAM each
- Storage: 100TB S3

---

## Best Practices

### 1. **Politeness**
- Always respect robots.txt
- Implement rate limiting per domain
- Use reasonable crawl delays (1-2 seconds)
- Identify your crawler with proper User-Agent

### 2. **Error Handling**
- Implement exponential backoff
- Use circuit breakers for problematic domains
- Log all errors with context
- Have dead letter queues for repeated failures

### 3. **Data Quality**
- Validate extracted data
- Handle encoding issues gracefully
- Deduplicate content (not just URLs)
- Store raw HTML for reprocessing

### 4. **Security**
- Sanitize all inputs
- Use HTTPS where possible
- Implement authentication for API
- Rate limit API endpoints

### 5. **Monitoring**
- Set up comprehensive metrics
- Create alerts for anomalies
- Log structured data (JSON)
- Use distributed tracing

---

## Future Enhancements

1. **Distributed Coordination**
   - Use Apache ZooKeeper or etcd for coordination
   - Implement leader election for frontier service

2. **Machine Learning**
   - Priority prediction based on content value
   - Smart scheduling based on update frequency
   - Content classification and filtering

3. **Advanced Features**
   - JavaScript rendering (Playwright/Puppeteer)
   - Screenshot capture
   - Form submission and interaction
   - API endpoint discovery

4. **Optimization**
   - URL deduplication using MinHash
   - Content deduplication using SimHash
   - Intelligent recrawling based on change detection
   - Geo-distributed crawling

---

## Conclusion

This architecture provides a highly scalable, fault-tolerant web crawler that can handle millions of pages per day. The key design principles are:

- **Horizontal scalability**: Every component scales independently
- **Fault tolerance**: No single point of failure
- **Efficiency**: Smart deduplication and caching
- **Politeness**: Respects robots.txt and rate limits
- **Observability**: Comprehensive metrics and logging

The system can start small (10 workers) and scale to thousands of workers as needed, handling billions of URLs efficiently.
