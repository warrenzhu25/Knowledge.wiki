# Multi-Threaded Web Crawler Design

## Table of Contents
1. [Overview](#overview)
2. [Requirements](#requirements)
3. [System Architecture](#system-architecture)
4. [Core Components](#core-components)
5. [Data Structures](#data-structures)
6. [Algorithms](#algorithms)
7. [Threading Model](#threading-model)
8. [Memory Optimization](#memory-optimization)
9. [Error Handling](#error-handling)
10. [Performance Considerations](#performance-considerations)

---

## Overview

This document describes the design of a multi-threaded web crawler that efficiently crawls a specific domain and counts unique URLs. The crawler is designed to handle large-scale crawling operations while respecting web standards and optimizing resource usage.

### Key Features
- **Circular Reference Handling**: Prevents infinite loops by tracking visited URLs
- **Invalid URL Detection**: Validates and normalizes URLs before crawling
- **Rate Limiting**: Respects politeness policies with configurable delays
- **Exponential Backoff**: Handles temporary failures gracefully
- **Robots.txt Compliance**: Respects website crawling policies
- **Redirect Support**: Handles HTTP redirects (301, 302, 307, 308)
- **Memory Optimization**: Uses efficient data structures for large datasets

---

## Requirements

### Functional Requirements
1. **URL Discovery**: Extract all links from HTML pages
2. **Deduplication**: Track and count unique URLs without duplicates
3. **Domain Restriction**: Crawl only within the specified domain
4. **Robots.txt**: Parse and respect robots.txt directives
5. **Rate Limiting**: Enforce minimum delay between requests
6. **URL Validation**: Filter out invalid URLs and unsupported schemes

### Non-Functional Requirements
1. **Performance**: Handle 100+ concurrent requests
2. **Scalability**: Support crawling millions of URLs
3. **Memory Efficiency**: Optimize memory usage for large datasets
4. **Reliability**: Recover from network errors and timeouts
5. **Observability**: Provide progress tracking and statistics

---

## System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Main Crawler                         │
│  - Initialization                                       │
│  - Thread pool management                               │
│  - Statistics aggregation                               │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│                  URL Frontier                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ URL Queue    │  │ Visited Set  │  │ URL Filter   │  │
│  │ (Thread-safe)│  │ (Bloom+Set)  │  │ (Validator)  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│              Politeness Manager                         │
│  ┌──────────────┐  ┌──────────────┐                    │
│  │ Rate Limiter │  │ Robots.txt   │                    │
│  │ (Per-domain) │  │ Cache        │                    │
│  └──────────────┘  └──────────────┘                    │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│              Worker Thread Pool                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │Worker 1  │  │Worker 2  │  │Worker N  │              │
│  │          │  │          │  │          │              │
│  │ Fetcher  │  │ Fetcher  │  │ Fetcher  │              │
│  │ Parser   │  │ Parser   │  │ Parser   │              │
│  └──────────┘  └──────────┘  └──────────┘              │
└─────────────────┬───────────────────────────────────────┘
                  │
                  ▼
┌─────────────────────────────────────────────────────────┐
│                HTTP Client Layer                        │
│  - Connection pooling                                   │
│  - Timeout handling                                     │
│  - Redirect following                                   │
│  - Retry logic with exponential backoff                 │
└─────────────────────────────────────────────────────────┘
```

---

## Core Components

### 1. URL Frontier

**Purpose**: Manages the queue of URLs to be crawled and tracks visited URLs.

**Key Responsibilities**:
- Queue management with thread-safe operations
- URL deduplication using Bloom filter + Set
- URL normalization and validation
- Circular reference prevention

**Data Structures**:
- **Pending Queue**: Thread-safe queue (Queue.Queue) for URLs to crawl
- **Visited Set**: HashSet for exact URL tracking
- **Bloom Filter**: Probabilistic data structure for fast lookups (memory-efficient)

**Interface**:
```python
class URLFrontier:
    def add_url(url: str, depth: int) -> bool
    def get_next_url() -> Optional[Tuple[str, int]]
    def mark_visited(url: str) -> None
    def is_visited(url: str) -> bool
    def get_queue_size() -> int
    def get_visited_count() -> int
```

### 2. Politeness Manager

**Purpose**: Ensures the crawler respects website policies and rate limits.

**Key Responsibilities**:
- Enforce rate limiting (minimum delay between requests)
- Parse and cache robots.txt files
- Check URL permissions against robots.txt rules
- Extract crawl-delay directives

**Components**:
- **Rate Limiter**: Per-domain timestamp tracking with threading locks
- **Robots.txt Parser**: Parses and caches robots.txt rules
- **Delay Calculator**: Computes wait time based on last access

**Interface**:
```python
class PolitenessManager:
    def can_fetch(url: str, user_agent: str) -> bool
    def get_crawl_delay(domain: str) -> float
    def wait_if_needed(domain: str) -> None
    def record_access(domain: str) -> None
```

### 3. HTTP Fetcher

**Purpose**: Handles HTTP requests with retry logic and error handling.

**Key Responsibilities**:
- Send HTTP GET requests
- Follow redirects (up to max limit)
- Handle timeouts and network errors
- Implement exponential backoff for retries
- Maintain connection pooling

**Features**:
- **Timeout**: 30-second default timeout
- **Max Retries**: 3 attempts with exponential backoff (1s, 2s, 4s)
- **Redirect Limit**: Maximum 5 redirects
- **User-Agent**: Custom user-agent identification

**Interface**:
```python
class Fetcher:
    def fetch(url: str) -> FetchResult
    def fetch_robots_txt(domain: str) -> Optional[str]
```

**FetchResult**:
```python
@dataclass
class FetchResult:
    url: str                    # Final URL after redirects
    status_code: int           # HTTP status code
    content: Optional[bytes]   # Response content
    headers: Dict[str, str]    # Response headers
    error: Optional[str]       # Error message if failed
    redirect_chain: List[str]  # Chain of redirects
```

### 4. HTML Parser

**Purpose**: Extracts links from HTML content.

**Key Responsibilities**:
- Parse HTML using BeautifulSoup/lxml
- Extract all anchor tags with href attributes
- Resolve relative URLs to absolute URLs
- Filter out invalid and non-HTTP(S) URLs

**Interface**:
```python
class Parser:
    def parse_links(html: bytes, base_url: str) -> List[str]
    def extract_title(html: bytes) -> Optional[str]
```

### 5. URL Normalizer

**Purpose**: Normalize URLs for consistent deduplication.

**Normalization Rules**:
1. Convert scheme and domain to lowercase
2. Remove URL fragments (#section)
3. Remove default ports (80 for HTTP, 443 for HTTPS)
4. Sort query parameters alphabetically
5. Remove trailing slashes (except for domain root)
6. Decode percent-encoded characters where possible
7. Remove duplicate slashes in path

**Examples**:
```
Input:  HTTP://Example.COM:80/Path?z=1&a=2#fragment
Output: http://example.com/Path?a=2&z=1

Input:  https://example.com/page/
Output: https://example.com/page

Input:  https://example.com//path
Output: https://example.com/path
```

**Interface**:
```python
def normalize_url(url: str) -> Optional[str]
def is_valid_url(url: str) -> bool
def is_same_domain(url1: str, url2: str) -> bool
def extract_domain(url: str) -> str
```

### 6. Crawler Worker

**Purpose**: Orchestrates the crawling process for individual URLs.

**Workflow**:
1. Get next URL from frontier
2. Check robots.txt permission
3. Wait for rate limit if needed
4. Fetch the URL with retries
5. Parse HTML and extract links
6. Add discovered links to frontier
7. Update statistics

**Interface**:
```python
class CrawlerWorker:
    def __init__(frontier, fetcher, parser, politeness_manager)
    def process_url(url: str, depth: int) -> CrawlResult
```

---

## Data Structures

### 1. URL Deduplication Strategy

**Problem**: Need to track millions of URLs efficiently in memory.

**Solution**: Two-tier approach combining Bloom filter and HashSet.

#### Tier 1: Bloom Filter (First-pass filter)
- **Purpose**: Fast probabilistic check (O(1))
- **Memory**: ~12MB per million URLs at 1% false positive rate
- **Characteristics**:
  - No false negatives (if it says "not seen", it's definitely new)
  - Possible false positives (might say "seen" when actually new)

**Formula**:
```
m = -n * ln(p) / (ln(2)^2)
k = (m/n) * ln(2)

Where:
m = number of bits
n = number of elements
p = false positive probability
k = number of hash functions
```

For 10 million URLs with 1% false positive rate:
- Bits needed: ~95.8 million bits ≈ 11.5 MB
- Hash functions: ~7

#### Tier 2: HashSet (Definitive check)
- **Purpose**: Exact tracking of visited URLs
- **Memory**: ~500 bytes per URL (average)
- **Operations**: O(1) average case for add/lookup

**Combined Strategy**:
```python
def is_visited(url: str) -> bool:
    # Fast check with Bloom filter
    if url not in bloom_filter:
        return False

    # Definitive check with HashSet
    return url in visited_set

def mark_visited(url: str):
    bloom_filter.add(url)
    visited_set.add(url)
```

**Memory Calculation for 10M URLs**:
- Bloom filter: ~12 MB
- HashSet: ~500 MB (assuming 50 bytes per URL on average)
- Total: ~512 MB

### 2. Thread-Safe Queue

**Purpose**: Store pending URLs for crawling.

**Implementation**: Python's `queue.Queue` (thread-safe FIFO)

**Features**:
- Blocking `get()` operations when empty
- Thread-safe `put()` operations
- Support for task completion tracking (`task_done()`)

**Alternative**: `queue.PriorityQueue` for priority-based crawling

### 3. Domain Rate Limiting

**Purpose**: Track last access time per domain.

**Structure**:
```python
{
    "example.com": {
        "last_access": 1234567890.123,  # Unix timestamp
        "crawl_delay": 1.0,              # Seconds
        "lock": threading.Lock()         # Per-domain lock
    }
}
```

**Thread Safety**: Each domain has its own lock to prevent race conditions.

---

## Algorithms

### 1. URL Normalization Algorithm

```
FUNCTION normalize_url(url):
    1. Parse URL into components (scheme, domain, path, query, fragment)
    2. IF scheme NOT in ["http", "https"] THEN return None
    3. Convert scheme to lowercase
    4. Convert domain to lowercase
    5. Remove default ports (":80" for http, ":443" for https)
    6. Parse query string into key-value pairs
    7. Sort query parameters by key
    8. Rebuild query string with sorted parameters
    9. Remove fragment identifier
    10. Normalize path:
        - Remove duplicate slashes
        - Remove trailing slash (except for root "/")
        - Resolve relative paths (. and ..)
    11. Rebuild and return normalized URL
```

### 2. Crawling Algorithm (BFS)

```
FUNCTION crawl(seed_url, max_depth):
    1. frontier = URLFrontier()
    2. frontier.add_url(seed_url, depth=0)
    3. thread_pool = []

    4. FOR i = 1 TO num_threads:
        5. worker = CrawlerWorker(frontier, fetcher, parser, politeness)
        6. thread = Thread(target=worker.run)
        7. thread_pool.append(thread)
        8. thread.start()

    9. WHILE frontier.has_pending() OR any_thread_active():
        10. WAIT for completion or timeout

    11. FOR thread IN thread_pool:
        12. thread.join()

    13. RETURN statistics
```

### 3. Worker Processing Algorithm

```
FUNCTION worker_process():
    1. WHILE frontier.has_pending():
        2. url, depth = frontier.get_next_url()

        3. IF depth > max_depth THEN continue

        4. domain = extract_domain(url)

        5. IF NOT politeness.can_fetch(url) THEN
            6. Mark as blocked
            7. CONTINUE

        8. politeness.wait_if_needed(domain)

        9. result = fetcher.fetch(url) WITH retry logic

        10. politeness.record_access(domain)

        11. IF result.failed THEN
            12. Record error
            13. CONTINUE

        14. frontier.mark_visited(url)

        15. IF result.is_html THEN
            16. links = parser.parse_links(result.content, url)
            17. FOR link IN links:
                18. IF is_same_domain(link, seed_domain) THEN
                    19. frontier.add_url(link, depth + 1)
```

### 4. Exponential Backoff Algorithm

```
FUNCTION fetch_with_retry(url, max_retries=3):
    1. attempt = 0
    2. base_delay = 1.0  # seconds

    3. WHILE attempt < max_retries:
        4. TRY:
            5. result = http_get(url)
            6. IF result.success THEN return result
            7. IF result.status_code IN [429, 503] THEN
                8. delay = base_delay * (2 ^ attempt)  # Exponential
                9. SLEEP(delay)
                10. attempt += 1
            11. ELSE return result  # Non-retryable error

        12. CATCH timeout_error:
            13. delay = base_delay * (2 ^ attempt)
            14. SLEEP(delay)
            15. attempt += 1

        16. CATCH network_error:
            17. delay = base_delay * (2 ^ attempt)
            18. SLEEP(delay)
            19. attempt += 1

    20. RETURN error_result
```

### 5. Robots.txt Parsing

```
FUNCTION parse_robots_txt(content, user_agent):
    1. rules = {allow: [], disallow: [], crawl_delay: None}
    2. current_section = None
    3. applies_to_us = False

    4. FOR line IN content.split('\n'):
        5. line = line.strip().split('#')[0]  # Remove comments
        6. IF line.starts_with('User-agent:'):
            7. agent = line.split(':')[1].strip()
            8. applies_to_us = (agent == '*' OR agent == user_agent)

        9. ELSE IF applies_to_us:
            10. IF line.starts_with('Disallow:'):
                11. path = line.split(':')[1].strip()
                12. rules.disallow.append(path)

            13. ELSE IF line.starts_with('Allow:'):
                14. path = line.split(':')[1].strip()
                15. rules.allow.append(path)

            16. ELSE IF line.starts_with('Crawl-delay:'):
                17. delay = float(line.split(':')[1].strip())
                18. rules.crawl_delay = delay

    19. RETURN rules

FUNCTION can_fetch(url, robots_rules):
    1. path = extract_path(url)

    2. # Check Allow rules first (more specific)
    3. FOR allow_pattern IN robots_rules.allow:
        4. IF path.matches(allow_pattern) THEN return True

    5. # Check Disallow rules
    6. FOR disallow_pattern IN robots_rules.disallow:
        7. IF path.matches(disallow_pattern) THEN return False

    8. RETURN True  # Default: allow
```

---

## Threading Model

### Overview

The crawler uses a **Thread Pool** pattern with worker threads that process URLs concurrently.

### Thread Architecture

```
Main Thread
    │
    ├─── Thread Pool Manager
    │       │
    │       ├─── Worker Thread 1
    │       ├─── Worker Thread 2
    │       ├─── Worker Thread 3
    │       └─── Worker Thread N
    │
    ├─── Statistics Aggregator Thread (Optional)
    │
    └─── Shutdown Handler
```

### Thread Count Optimization

**Formula**: `num_threads = 2 * num_cpu_cores + 1` (for I/O-bound tasks)

**Reasoning**:
- Web crawling is primarily I/O-bound (network requests)
- More threads can be used than CPU cores
- Typical range: 10-100 threads depending on target domain

**Recommended Settings**:
- **Conservative**: 10-20 threads (respectful crawling)
- **Moderate**: 50 threads (balanced)
- **Aggressive**: 100+ threads (only with permission)

### Thread Synchronization

**Shared Resources**:
1. URL Frontier (Queue + Visited Set)
2. Politeness Manager (Domain access times)
3. Statistics Counters

**Synchronization Mechanisms**:

```python
# 1. Queue (built-in thread safety)
url_queue = queue.Queue()

# 2. Locks for visited set
visited_lock = threading.Lock()
with visited_lock:
    visited_set.add(url)

# 3. Per-domain locks for rate limiting
domain_locks = {}
domain_lock = domain_locks.setdefault(domain, threading.Lock())
with domain_lock:
    check_and_update_access_time()

# 4. Atomic counters
class AtomicCounter:
    def __init__(self):
        self.value = 0
        self.lock = threading.Lock()

    def increment(self):
        with self.lock:
            self.value += 1
            return self.value
```

### Thread Lifecycle

```
1. INITIALIZATION:
   - Create frontier, fetcher, parser, politeness manager
   - Add seed URL(s) to frontier

2. THREAD SPAWN:
   - Create N worker threads
   - Each worker runs in infinite loop

3. WORKER LOOP:
   WHILE True:
       - Get URL from frontier (blocking with timeout)
       - If timeout and frontier empty, break
       - Process URL
       - Add discovered links
       - Update statistics

4. SHUTDOWN:
   - Wait for all threads to complete
   - Aggregate final statistics
   - Cleanup resources
```

---

## Memory Optimization

### 1. Bloom Filter for URL Deduplication

**Memory Savings**: 95% reduction compared to storing all URLs in HashSet.

**Example**:
- 10M URLs in HashSet: ~500 MB
- 10M URLs in Bloom Filter: ~12 MB
- Savings: 488 MB (97.6% reduction)

**Trade-off**: Small false positive rate (1%) means some duplicate URLs might be recrawled.

### 2. URL Interning

**Problem**: Many URLs share common prefixes (domain, protocol).

**Solution**: Use string interning to deduplicate common substrings.

```python
import sys

# Intern URLs to save memory
url = sys.intern(url)
```

**Memory Savings**: 20-40% for URLs with common patterns.

### 3. Streaming HTML Parsing

**Problem**: Loading entire HTML into memory can be expensive for large pages.

**Solution**: Use streaming parsers that process HTML incrementally.

```python
# Don't do this:
soup = BeautifulSoup(large_html_content, 'html.parser')

# Do this:
from lxml.html import iterparse
for event, element in iterparse(html_stream):
    if element.tag == 'a':
        process_link(element.get('href'))
        element.clear()  # Free memory
```

### 4. Bounded Queue Size

**Problem**: Unbounded queue can grow infinitely with memory.

**Solution**: Use bounded queue with backpressure.

```python
url_queue = queue.Queue(maxsize=100000)
```

**Effect**: When queue is full, producers block until space available.

### 5. Lazy Loading and Garbage Collection

**Strategies**:
```python
import gc

# 1. Don't store content unless needed
def process_page(html):
    links = extract_links(html)
    del html  # Explicit deletion
    gc.collect()  # Force garbage collection
    return links

# 2. Use generators instead of lists
def extract_links(html):
    for link in soup.find_all('a'):
        yield link.get('href')  # Yield instead of append

# 3. Clear temporary data structures
soup.decompose()  # Release memory
```

### 6. Memory Profiling

**Estimated Memory Usage**:

For crawling 10 million URLs:

| Component | Memory | Notes |
|-----------|--------|-------|
| Bloom Filter | 12 MB | 1% false positive rate |
| Visited Set (10M URLs) | 500 MB | Average 50 bytes/URL |
| Pending Queue (100K URLs) | 5 MB | Bounded queue |
| Thread Stacks (100 threads) | 100 MB | ~1MB per thread |
| HTTP Connections (100) | 50 MB | Connection pool |
| Parsing Buffers | 100 MB | Temporary HTML storage |
| Robots.txt Cache | 10 MB | 1000 domains cached |
| **Total** | **~780 MB** | **For 10M URLs** |

**Optimization Tips**:
1. Set Bloom filter size based on expected URL count
2. Use bounded queues to limit memory growth
3. Clear parsed HTML immediately after link extraction
4. Implement periodic garbage collection
5. Monitor memory usage and adjust thread count accordingly

---

## Error Handling

### 1. Error Categories

#### Network Errors
- **Connection Timeout**: Server doesn't respond
- **Read Timeout**: Response too slow
- **Connection Refused**: Server not accepting connections
- **DNS Resolution Failure**: Domain doesn't exist

**Handling**: Retry with exponential backoff (3 attempts)

#### HTTP Errors
- **4xx Client Errors**: Invalid request, not found, forbidden
  - **Handling**: Log and skip, don't retry
- **5xx Server Errors**: Server temporarily unavailable
  - **Handling**: Retry with backoff

#### Parsing Errors
- **Malformed HTML**: Invalid or broken HTML
  - **Handling**: Use lenient parser, extract what's possible
- **Encoding Issues**: Non-UTF8 or unknown encoding
  - **Handling**: Try multiple encodings, fallback to chardet

#### Application Errors
- **Invalid URL**: Malformed or unsupported URL
  - **Handling**: Validate and skip
- **Circular Reference**: URL already visited
  - **Handling**: Deduplicate and skip
- **Max Depth Exceeded**: URL beyond depth limit
  - **Handling**: Skip without error

### 2. Retry Strategy

```
Error Type               | Retry | Backoff | Max Attempts
-------------------------|-------|---------|-------------
Connection Timeout       | Yes   | Exp     | 3
Read Timeout            | Yes   | Exp     | 3
Connection Refused      | Yes   | Exp     | 2
5xx Server Error        | Yes   | Exp     | 3
4xx Client Error        | No    | -       | 0
DNS Resolution Failure  | Yes   | Linear  | 2
Parsing Error           | No    | -       | 0
```

**Exponential Backoff**: 1s, 2s, 4s, 8s, 16s
**Linear Backoff**: 1s, 2s, 3s

### 3. Error Logging

**Log Levels**:
- **ERROR**: Critical failures that stop crawling
- **WARNING**: Recoverable errors (retries, skipped URLs)
- **INFO**: Normal operations (crawled URL, found N links)
- **DEBUG**: Detailed information (HTTP headers, parsing details)

**Structured Logging**:
```json
{
    "timestamp": "2024-01-15T10:30:45Z",
    "level": "ERROR",
    "component": "fetcher",
    "url": "https://example.com/page",
    "error_type": "ConnectionTimeout",
    "attempt": 3,
    "message": "Failed after 3 retries"
}
```

### 4. Circuit Breaker Pattern

**Purpose**: Prevent wasting resources on consistently failing domains.

**States**:
1. **CLOSED**: Normal operation
2. **OPEN**: Fail fast, don't attempt requests
3. **HALF_OPEN**: Try one request to test recovery

**Algorithm**:
```
IF failures > threshold IN time_window THEN
    state = OPEN
    wait for cooldown_period
    state = HALF_OPEN
    IF next_request succeeds THEN
        state = CLOSED
    ELSE
        state = OPEN
```

**Configuration**:
- Failure threshold: 10 consecutive failures
- Time window: 60 seconds
- Cooldown period: 300 seconds (5 minutes)

---

## Performance Considerations

### 1. Throughput Optimization

**Target**: 100-1000 URLs per second

**Factors**:
- **Thread Count**: More threads = higher throughput (up to a point)
- **Rate Limiting**: Politeness vs. speed trade-off
- **Network Latency**: Faster connections = higher throughput
- **Parsing Speed**: Efficient HTML parsing matters

**Bottlenecks**:
1. **Network I/O**: Usually the main bottleneck
2. **Rate Limiting**: Intentional slowdown for politeness
3. **CPU (Parsing)**: Can bottleneck with complex HTML
4. **Memory**: Can limit thread count and queue size

### 2. Latency Optimization

**Connection Pooling**:
```python
# Reuse connections for same domain
session = requests.Session()
adapter = requests.adapters.HTTPAdapter(
    pool_connections=100,
    pool_maxsize=100,
    max_retries=0
)
session.mount('http://', adapter)
session.mount('https://', adapter)
```

**DNS Caching**:
```python
# Cache DNS lookups
dns_cache = {}

def get_ip(domain):
    if domain not in dns_cache:
        dns_cache[domain] = socket.gethostbyname(domain)
    return dns_cache[domain]
```

**Keep-Alive Connections**:
- Reuse TCP connections
- Reduce TLS handshake overhead
- Significant speedup for multiple requests to same domain

### 3. Scalability

**Horizontal Scaling** (Multiple Machines):
- Distributed URL frontier (Redis, Kafka)
- Shared visited set (Redis Set)
- Worker coordination (ZooKeeper, etcd)

**Vertical Scaling** (Single Machine):
- More CPU cores → More threads
- More memory → Larger Bloom filter, bigger queue
- Faster network → Higher throughput

**Estimated Capacity**:

| Setup | Threads | URLs/sec | Daily Volume |
|-------|---------|----------|--------------|
| Laptop | 10 | 10-20 | 864K - 1.7M |
| Server | 50 | 50-100 | 4.3M - 8.6M |
| High-end | 100 | 100-200 | 8.6M - 17.2M |
| Distributed | 1000+ | 1000+ | 86M+ |

### 4. Monitoring Metrics

**Key Metrics**:
1. **URLs per second**: Throughput
2. **Queue depth**: Pending URLs
3. **Visited count**: Total unique URLs found
4. **Error rate**: Percentage of failed requests
5. **Average response time**: Network performance
6. **Memory usage**: Resource utilization
7. **Thread utilization**: Worker efficiency

**Dashboard**:
```
Crawler Statistics
==================
URLs Visited:        1,234,567
URLs Pending:          567,890
URLs/sec:                 145
Errors:                 1,234 (0.1%)
Avg Response Time:      250ms
Memory Usage:          650MB
Active Threads:         95/100
Uptime:              2h 34m
```

---

## Security Considerations

### 1. URL Validation

**Prevent**:
- **SSRF (Server-Side Request Forgery)**: Don't crawl internal IPs
- **File System Access**: Filter file:// URLs
- **Command Injection**: Sanitize URLs before logging

**Validation**:
```python
def is_safe_url(url):
    parsed = urlparse(url)

    # Only HTTP(S)
    if parsed.scheme not in ['http', 'https']:
        return False

    # No localhost or private IPs
    if parsed.netloc in ['localhost', '127.0.0.1', '0.0.0.0']:
        return False

    # No private IP ranges (10.x, 192.168.x, 172.16-31.x)
    if is_private_ip(parsed.netloc):
        return False

    return True
```

### 2. Resource Limits

**Prevent DoS**:
- **Max page size**: 10 MB (reject larger)
- **Max redirects**: 5 hops
- **Request timeout**: 30 seconds
- **Rate limiting**: Enforce minimum delays

### 3. User-Agent Identification

**Responsible Crawling**:
```
User-Agent: MyWebCrawler/1.0 (+https://example.com/bot; contact@example.com)
```

**Include**:
- Crawler name and version
- Contact information
- Link to crawler policy page

---

## Testing Strategy

### 1. Unit Tests

**Components to Test**:
- URL normalization
- URL validation
- Robots.txt parsing
- Rate limiting logic
- Bloom filter operations

**Example**:
```python
def test_url_normalization():
    assert normalize_url('HTTP://EXAMPLE.COM:80/') == 'http://example.com/'
    assert normalize_url('https://example.com:443/path') == 'https://example.com/path'
    assert normalize_url('https://example.com/path?b=2&a=1') == 'https://example.com/path?a=1&b=2'
```

### 2. Integration Tests

**Scenarios**:
- Crawl test website with known structure
- Test robots.txt compliance
- Test rate limiting enforcement
- Test redirect handling
- Test error recovery

### 3. Load Tests

**Metrics**:
- Maximum sustainable throughput
- Memory usage under load
- Thread pool behavior
- Queue depth dynamics

### 4. Mock Testing

**Mock Components**:
- HTTP responses (avoid hitting real websites)
- DNS lookups
- Robots.txt files

**Example**:
```python
@mock.patch('requests.get')
def test_fetcher(mock_get):
    mock_get.return_value.status_code = 200
    mock_get.return_value.content = b'<html>...</html>'

    result = fetcher.fetch('https://example.com')
    assert result.status_code == 200
```

---

## Configuration

### Configuration Parameters

```python
class CrawlerConfig:
    # Crawling
    seed_url: str = "https://example.com"
    max_depth: int = 3
    max_urls: int = 10000

    # Threading
    num_threads: int = 50
    queue_maxsize: int = 100000

    # Politeness
    crawl_delay: float = 1.0  # seconds
    respect_robots_txt: bool = True
    user_agent: str = "MyWebCrawler/1.0"

    # HTTP
    request_timeout: int = 30  # seconds
    max_retries: int = 3
    max_redirects: int = 5

    # Memory
    bloom_filter_capacity: int = 10000000
    bloom_filter_error_rate: float = 0.01

    # Limits
    max_page_size: int = 10 * 1024 * 1024  # 10 MB
```

---

## Future Enhancements

### 1. Distributed Crawling
- Multiple crawler instances
- Shared URL frontier (Redis)
- Distributed deduplication
- Coordinator service

### 2. Advanced Features
- JavaScript rendering (Selenium, Puppeteer)
- Screenshot capture
- Content extraction and indexing
- Sitemap.xml support
- URL prioritization

### 3. Persistence
- Save crawl state to disk
- Resume interrupted crawls
- Store crawled content
- Export results (JSON, CSV, Database)

### 4. Analytics
- Link graph construction
- PageRank calculation
- Domain statistics
- Content analysis

---

## Conclusion

This design provides a robust, efficient, and scalable multi-threaded web crawler that:

✅ **Handles circular references** through Bloom filter + Set deduplication
✅ **Validates URLs** with comprehensive normalization and filtering
✅ **Implements rate limiting** with per-domain politeness enforcement
✅ **Uses exponential backoff** for reliable error recovery
✅ **Respects robots.txt** with caching and proper parsing
✅ **Supports redirects** with configurable hop limits
✅ **Optimizes memory** using Bloom filters and bounded queues

The architecture is designed to be maintainable, testable, and extensible, making it suitable for both educational purposes and production use cases.
