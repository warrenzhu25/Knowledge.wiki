# Message Queue System Performance Debugging Plan

## Table of Contents
1. [Problem Overview](#problem-overview)
2. [Pre-Debugging Checklist](#pre-debugging-checklist)
3. [Diagnostic Phase: Data Collection](#diagnostic-phase-data-collection)
4. [Issue 1: Race Conditions in Concurrent Processing](#issue-1-race-conditions-in-concurrent-processing)
5. [Issue 2: Memory Leaks from Unclosed Connections](#issue-2-memory-leaks-from-unclosed-connections)
6. [Issue 3: Silent Failures from Improper Error Handling](#issue-3-silent-failures-from-improper-error-handling)
7. [Issue 4: Inefficient Connection Pooling](#issue-4-inefficient-connection-pooling)
8. [Issue 5: Deadlocks in Multi-threaded Environments](#issue-5-deadlocks-in-multi-threaded-environments)
9. [Systematic Debugging Workflow](#systematic-debugging-workflow)
10. [Root Cause Analysis Framework](#root-cause-analysis-framework)
11. [Solutions and Remediation](#solutions-and-remediation)
12. [Prevention and Monitoring](#prevention-and-monitoring)

---

## Problem Overview

### Symptoms
- **Performance Degradation**: System slows down under high load
- **Message Processing Delays**: Increasing latency in message consumption
- **Resource Exhaustion**: CPU, memory, or connection limits reached
- **Inconsistent Behavior**: Works fine under low load, fails under stress
- **Silent Failures**: Messages lost or not processed without error logs

### Impact Assessment
```
Performance Metric       | Normal Load | High Load | Degradation
------------------------|-------------|-----------|-------------
Message Throughput      | 10K msg/s   | 2K msg/s  | 80% ↓
Processing Latency (p99)| 50ms        | 5000ms    | 100x ↑
Memory Usage            | 2GB         | 12GB      | 6x ↑
Connection Count        | 100         | 1000+     | 10x ↑
Error Rate              | 0.01%       | 15%       | 1500x ↑
```

### Common Root Causes
1. **Race Conditions**: Concurrent access to shared resources
2. **Memory Leaks**: Accumulation of unclosed connections/resources
3. **Error Swallowing**: Silent failures masking real issues
4. **Connection Pool Exhaustion**: Too many connections or inefficient reuse
5. **Deadlocks**: Circular wait conditions in locks

---

## Pre-Debugging Checklist

### Information Gathering

```markdown
## System Configuration
- [ ] Message Queue Type: (RabbitMQ / Kafka / SQS / Redis / etc.)
- [ ] Message Queue Version: _______________
- [ ] Client Library Version: _______________
- [ ] Programming Language/Runtime: _______________
- [ ] Number of Producers: _______________
- [ ] Number of Consumers: _______________
- [ ] Deployment Environment: (Docker / K8s / VM / Bare Metal)

## Baseline Metrics
- [ ] Normal message rate: _______________ msg/s
- [ ] High load threshold: _______________ msg/s
- [ ] Normal memory usage: _______________ MB
- [ ] Normal CPU usage: _______________ %
- [ ] Number of queues/topics: _______________
- [ ] Average message size: _______________ bytes
- [ ] Message processing time (avg): _______________ ms

## Degradation Timeline
- [ ] When did degradation start? _______________
- [ ] Was there a code deployment? Yes / No
- [ ] Was there a config change? Yes / No
- [ ] Was there a traffic spike? Yes / No
- [ ] Is degradation consistent or intermittent? _______________
```

### Required Tools

```bash
# Install monitoring and debugging tools

# System monitoring
apt-get install htop iotop nethogs sysstat

# Memory profiling
pip install memory-profiler pympler objgraph

# Python thread debugging
pip install py-spy

# Java thread debugging (if applicable)
# Download VisualVM or use jstack

# Network monitoring
apt-get install tcpdump wireshark-cli

# Message queue specific tools
# RabbitMQ: rabbitmqadmin
# Kafka: kafka-console-consumer, kafka-consumer-groups
```

---

## Diagnostic Phase: Data Collection

### Step 1: Capture System Metrics

```bash
#!/bin/bash
# collect_metrics.sh - Run during high load

OUTPUT_DIR="./debug_$(date +%Y%m%d_%H%M%S)"
mkdir -p $OUTPUT_DIR

echo "Collecting system metrics..."

# CPU and memory
top -b -n 10 -d 1 > "$OUTPUT_DIR/top.log" &
vmstat 1 60 > "$OUTPUT_DIR/vmstat.log" &

# Memory details
cat /proc/meminfo > "$OUTPUT_DIR/meminfo_start.log"
sleep 60
cat /proc/meminfo > "$OUTPUT_DIR/meminfo_end.log"

# Disk I/O
iostat -x 1 60 > "$OUTPUT_DIR/iostat.log" &

# Network
netstat -an > "$OUTPUT_DIR/netstat.log"
ss -s > "$OUTPUT_DIR/socket_summary.log"

# Process info
ps aux --sort=-%mem | head -20 > "$OUTPUT_DIR/top_memory_processes.log"
ps aux --sort=-%cpu | head -20 > "$OUTPUT_DIR/top_cpu_processes.log"

# Open files
lsof -p $(pgrep -f "your_app_name") > "$OUTPUT_DIR/open_files.log"

# Thread dump (Python)
py-spy dump --pid $(pgrep -f "your_app_name") > "$OUTPUT_DIR/thread_dump.log"

# Wait for background jobs
wait

echo "Metrics collected in $OUTPUT_DIR"
```

### Step 2: Message Queue Metrics

#### For RabbitMQ
```bash
#!/bin/bash
# rabbitmq_metrics.sh

# Queue stats
rabbitmqctl list_queues name messages consumers memory \
  messages_ready messages_unacknowledged \
  > rabbitmq_queues.log

# Connection stats
rabbitmqctl list_connections name state channels \
  recv_oct send_oct \
  > rabbitmq_connections.log

# Channel stats
rabbitmqctl list_channels connection number consumer_count \
  messages_unacknowledged \
  > rabbitmq_channels.log

# Management API (more detailed)
curl -u guest:guest http://localhost:15672/api/queues \
  | jq '.' > rabbitmq_queue_details.json

curl -u guest:guest http://localhost:15672/api/connections \
  | jq '.' > rabbitmq_connection_details.json
```

#### For Kafka
```bash
#!/bin/bash
# kafka_metrics.sh

# Consumer group lag
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --all-groups --describe \
  > kafka_consumer_lag.log

# Topic details
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe \
  > kafka_topics.log

# JMX metrics (if enabled)
echo "Fetching JMX metrics..."
# Use jconsole or custom JMX client
```

### Step 3: Application Logs Analysis

```bash
#!/bin/bash
# analyze_logs.sh

LOG_FILE="/var/log/app/application.log"
TIMEFRAME="1 hour ago"

echo "=== Error Analysis ==="
# Count errors by type
grep -i "error" $LOG_FILE | \
  awk '{print $NF}' | sort | uniq -c | sort -rn | head -20

echo "=== Exception Analysis ==="
# Find exception patterns
grep -i "exception\|traceback" $LOG_FILE | \
  grep -o ".*Exception" | sort | uniq -c | sort -rn

echo "=== Connection Issues ==="
# Find connection-related errors
grep -iE "connection|timeout|refused" $LOG_FILE | \
  wc -l

echo "=== Message Processing ==="
# Analyze message processing times
grep "Processing time" $LOG_FILE | \
  awk '{print $NF}' | \
  awk '{sum+=$1; count++} END {print "Avg:", sum/count, "Count:", count}'
```

---

## Issue 1: Race Conditions in Concurrent Processing

### Symptoms
- Inconsistent message processing results
- Duplicate processing of the same message
- Lost updates to shared state
- Sporadic failures that are hard to reproduce

### Diagnostic Steps

#### 1.1: Identify Shared State

```python
# Find all shared state in your codebase
# shared_state_analysis.py

import ast
import os

class SharedStateDetector(ast.NodeVisitor):
    """
    Detect potential shared state:
    - Global variables
    - Class variables
    - Shared dictionaries/lists
    """
    def __init__(self):
        self.global_vars = []
        self.class_vars = []
        self.shared_collections = []

    def visit_Global(self, node):
        self.global_vars.extend(node.names)
        self.generic_visit(node)

    def visit_ClassDef(self, node):
        for item in node.body:
            if isinstance(item, ast.Assign):
                for target in item.targets:
                    if isinstance(target, ast.Name):
                        self.class_vars.append(f"{node.name}.{target.id}")
        self.generic_visit(node)

    def visit_Assign(self, node):
        # Detect shared dict/list assignments
        if isinstance(node.value, (ast.Dict, ast.List)):
            for target in node.targets:
                if isinstance(target, ast.Name):
                    self.shared_collections.append(target.id)
        self.generic_visit(node)

def analyze_file(filepath):
    with open(filepath, 'r') as f:
        tree = ast.parse(f.read())
    detector = SharedStateDetector()
    detector.visit(tree)
    return detector

# Usage
for root, dirs, files in os.walk('./src'):
    for file in files:
        if file.endswith('.py'):
            filepath = os.path.join(root, file)
            result = analyze_file(filepath)
            if result.global_vars or result.class_vars:
                print(f"\n{filepath}:")
                print(f"  Globals: {result.global_vars}")
                print(f"  Class vars: {result.class_vars}")
```

#### 1.2: Detect Race Conditions

```python
# race_condition_detector.py
import threading
import time
from functools import wraps

class RaceConditionDetector:
    """
    Decorator to detect potential race conditions
    Tracks concurrent access to functions
    """
    def __init__(self):
        self.active_calls = {}
        self.lock = threading.Lock()
        self.race_conditions = []

    def monitor(self, func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            func_name = func.__name__
            thread_id = threading.current_thread().ident

            # Check for concurrent access
            with self.lock:
                if func_name in self.active_calls:
                    # Race condition detected!
                    other_thread = self.active_calls[func_name]
                    self.race_conditions.append({
                        'function': func_name,
                        'thread1': other_thread,
                        'thread2': thread_id,
                        'timestamp': time.time()
                    })
                    print(f"⚠️  RACE CONDITION: {func_name} accessed by "
                          f"threads {other_thread} and {thread_id}")

                self.active_calls[func_name] = thread_id

            try:
                result = func(*args, **kwargs)
                return result
            finally:
                with self.lock:
                    if func_name in self.active_calls:
                        del self.active_calls[func_name]

        return wrapper

# Usage
detector = RaceConditionDetector()

@detector.monitor
def process_message(message):
    # Your message processing logic
    shared_state['count'] += 1  # Potential race!
    return message

# Run under load and check detector.race_conditions
```

#### 1.3: Thread-Safe Patterns

```python
# thread_safe_patterns.py
import threading
from queue import Queue
from contextlib import contextmanager

# Pattern 1: Lock-based synchronization
class ThreadSafeCounter:
    """Thread-safe counter with lock"""
    def __init__(self):
        self._count = 0
        self._lock = threading.Lock()

    def increment(self):
        with self._lock:
            self._count += 1
            return self._count

    def get(self):
        with self._lock:
            return self._count

# Pattern 2: Thread-local storage
thread_local = threading.local()

def get_connection():
    """Each thread gets its own connection"""
    if not hasattr(thread_local, 'connection'):
        thread_local.connection = create_new_connection()
    return thread_local.connection

# Pattern 3: Lock-free with threading.Lock as context manager
class MessageProcessor:
    def __init__(self):
        self.processing_ids = set()
        self.lock = threading.Lock()

    def can_process(self, message_id):
        """Check and mark message for processing atomically"""
        with self.lock:
            if message_id in self.processing_ids:
                return False  # Already being processed
            self.processing_ids.add(message_id)
            return True

    def mark_complete(self, message_id):
        """Mark message as completed"""
        with self.lock:
            self.processing_ids.discard(message_id)

# Pattern 4: Immutable message handling
from dataclasses import dataclass
from typing import Optional

@dataclass(frozen=True)  # Immutable!
class Message:
    id: str
    content: str
    timestamp: float
    retry_count: int = 0

    def with_retry(self):
        """Create new instance with incremented retry"""
        return Message(
            id=self.id,
            content=self.content,
            timestamp=self.timestamp,
            retry_count=self.retry_count + 1
        )
```

### Fix: Implement Proper Synchronization

```python
# Before: Race condition
class MessageConsumer:
    def __init__(self):
        self.processed_count = 0  # Shared state!

    def process_message(self, message):
        # Multiple threads can execute this simultaneously
        self.processed_count += 1  # RACE CONDITION!
        # Process message...

# After: Thread-safe
class MessageConsumer:
    def __init__(self):
        self.processed_count = 0
        self._count_lock = threading.Lock()

    def process_message(self, message):
        # Safe increment
        with self._count_lock:
            self.processed_count += 1

        # Or better: use atomic operations
        # from threading import atomic (Python 3.12+)
        # Or use multiprocessing.Value for shared counter

# Better: Avoid shared state entirely
class MessageConsumer:
    def __init__(self, metrics_queue: Queue):
        self.metrics_queue = metrics_queue

    def process_message(self, message):
        # Process message...

        # Report metrics via queue (thread-safe)
        self.metrics_queue.put({
            'type': 'processed',
            'message_id': message.id
        })

# Separate metrics aggregator
def metrics_aggregator(metrics_queue):
    processed_count = 0
    while True:
        metric = metrics_queue.get()
        if metric['type'] == 'processed':
            processed_count += 1
```

---

## Issue 2: Memory Leaks from Unclosed Connections

### Symptoms
- Gradually increasing memory usage over time
- Eventually hitting OOM (Out of Memory)
- Growing number of open file descriptors
- Connection pool exhaustion errors

### Diagnostic Steps

#### 2.1: Memory Profiling

```python
# memory_profiler_script.py
from memory_profiler import profile
import tracemalloc
import gc

# Method 1: Line-by-line memory profiling
@profile
def process_messages_batch(messages):
    """Profile memory usage line by line"""
    results = []
    for msg in messages:
        result = process_message(msg)
        results.append(result)
    return results

# Method 2: Snapshot comparison
def detect_memory_leaks():
    """Take memory snapshots and compare"""
    # Start tracking
    tracemalloc.start()

    # Take snapshot before
    snapshot1 = tracemalloc.take_snapshot()

    # Process 1000 messages
    for i in range(1000):
        process_message(f"message_{i}")

    # Force garbage collection
    gc.collect()

    # Take snapshot after
    snapshot2 = tracemalloc.take_snapshot()

    # Compare
    top_stats = snapshot2.compare_to(snapshot1, 'lineno')

    print("[ Top 10 memory increases ]")
    for stat in top_stats[:10]:
        print(stat)

# Method 3: Object growth tracking
from pympler import tracker

memory_tracker = tracker.SummaryTracker()

def check_object_growth():
    """Track object creation"""
    # Process messages
    for i in range(1000):
        process_message(f"message_{i}")

    # Print summary
    memory_tracker.print_diff()

# Method 4: Continuous monitoring
import psutil
import time

def monitor_memory_continuous(duration_seconds=300):
    """Monitor memory every second"""
    process = psutil.Process()
    start_time = time.time()

    memory_samples = []

    while time.time() - start_time < duration_seconds:
        mem_info = process.memory_info()
        memory_samples.append({
            'timestamp': time.time(),
            'rss_mb': mem_info.rss / 1024 / 1024,
            'vms_mb': mem_info.vms / 1024 / 1024,
            'percent': process.memory_percent()
        })
        time.sleep(1)

    # Analyze trend
    initial = memory_samples[0]['rss_mb']
    final = memory_samples[-1]['rss_mb']
    growth = final - initial

    print(f"Initial memory: {initial:.2f} MB")
    print(f"Final memory: {final:.2f} MB")
    print(f"Growth: {growth:.2f} MB ({growth/initial*100:.1f}%)")

    if growth > initial * 0.1:  # More than 10% growth
        print("⚠️  Potential memory leak detected!")

    return memory_samples
```

#### 2.2: Connection Leak Detection

```python
# connection_leak_detector.py
import weakref
import atexit
from typing import Set, Optional

class ConnectionTracker:
    """Track all created connections to detect leaks"""

    def __init__(self):
        self._connections: Set[weakref.ref] = set()
        self._connection_count = 0
        atexit.register(self.report)

    def register(self, connection):
        """Register a new connection"""
        self._connection_count += 1

        # Use weak reference so we don't prevent GC
        ref = weakref.ref(connection, self._on_connection_deleted)
        self._connections.add(ref)

        print(f"Connection created: {self._connection_count} total, "
              f"{len(self._alive_connections())} alive")

    def _on_connection_deleted(self, ref):
        """Called when connection is garbage collected"""
        self._connections.discard(ref)

    def _alive_connections(self):
        """Get list of still-alive connections"""
        return [ref for ref in self._connections if ref() is not None]

    def report(self):
        """Report unclosed connections"""
        alive = self._alive_connections()
        if alive:
            print(f"\n⚠️  WARNING: {len(alive)} connections were not closed!")
            print("This indicates a connection leak.")

    def check_leaks(self):
        """Manual leak check"""
        import gc
        gc.collect()  # Force garbage collection

        alive = self._alive_connections()
        total = self._connection_count

        print(f"\nConnection Leak Report:")
        print(f"  Total created: {total}")
        print(f"  Still alive: {len(alive)}")
        print(f"  Properly closed: {total - len(alive)}")

        if len(alive) > 0:
            print(f"\n⚠️  {len(alive)} connections are still open!")
            return True
        return False

# Global tracker
connection_tracker = ConnectionTracker()

# Usage: Instrument your connection creation
class MessageQueueConnection:
    def __init__(self, host, port):
        self.host = host
        self.port = port
        self._socket = self._create_socket()

        # Register with tracker
        connection_tracker.register(self)

    def close(self):
        if self._socket:
            self._socket.close()
            self._socket = None

    def __del__(self):
        # If this prints, connection wasn't explicitly closed!
        if self._socket:
            print(f"⚠️  Connection to {self.host}:{self.port} was not closed!")

# System-wide connection monitoring
def monitor_system_connections():
    """Monitor system-wide connection count"""
    import subprocess

    # Count ESTABLISHED connections
    result = subprocess.run(
        ["netstat", "-an"],
        capture_output=True,
        text=True
    )

    lines = result.stdout.split('\n')
    established = [l for l in lines if 'ESTABLISHED' in l]

    print(f"Total ESTABLISHED connections: {len(established)}")

    # Count by remote host
    from collections import Counter
    hosts = Counter()
    for line in established:
        parts = line.split()
        if len(parts) >= 5:
            remote = parts[4].split(':')[0]
            hosts[remote] += 1

    print("\nTop 10 hosts by connection count:")
    for host, count in hosts.most_common(10):
        print(f"  {host}: {count} connections")
```

#### 2.3: Common Leak Patterns

```python
# leak_patterns.py

# ❌ BAD: Connection leak
def process_message_bad(message):
    connection = create_connection()
    result = connection.send(message)
    return result  # Connection never closed!

# ✅ GOOD: Explicit close
def process_message_good(message):
    connection = create_connection()
    try:
        result = connection.send(message)
        return result
    finally:
        connection.close()  # Always closes

# ✅ BETTER: Context manager
def process_message_best(message):
    with create_connection() as connection:
        result = connection.send(message)
        return result  # Automatically closed

# ❌ BAD: Exception prevents cleanup
def process_batch_bad(messages):
    connections = [create_connection() for _ in range(10)]

    for msg in messages:
        conn = connections[hash(msg) % len(connections)]
        conn.send(msg)  # If this throws, connections never closed!

# ✅ GOOD: Cleanup in finally
def process_batch_good(messages):
    connections = [create_connection() for _ in range(10)]

    try:
        for msg in messages:
            conn = connections[hash(msg) % len(connections)]
            conn.send(msg)
    finally:
        for conn in connections:
            try:
                conn.close()
            except Exception as e:
                print(f"Error closing connection: {e}")

# ❌ BAD: Circular reference prevents GC
class MessageProcessor:
    def __init__(self):
        self.connection = create_connection()
        self.connection.processor = self  # Circular reference!

# ✅ GOOD: Weak reference
import weakref

class MessageProcessor:
    def __init__(self):
        self.connection = create_connection()
        self.connection.processor = weakref.ref(self)  # Won't prevent GC

# ❌ BAD: Growing cache without bounds
class MessageCache:
    def __init__(self):
        self.cache = {}  # Unbounded!

    def store(self, key, value):
        self.cache[key] = value  # Never evicted!

# ✅ GOOD: Bounded cache with LRU
from functools import lru_cache
from collections import OrderedDict

class MessageCache:
    def __init__(self, maxsize=1000):
        self.cache = OrderedDict()
        self.maxsize = maxsize

    def store(self, key, value):
        if key in self.cache:
            # Move to end (most recently used)
            self.cache.move_to_end(key)
        self.cache[key] = value

        # Evict oldest if over limit
        if len(self.cache) > self.maxsize:
            self.cache.popitem(last=False)
```

### Fix: Proper Resource Management

```python
# proper_resource_management.py
from contextlib import contextmanager
import atexit

class ConnectionPool:
    """Proper connection pool with lifecycle management"""

    def __init__(self, max_connections=10):
        self.max_connections = max_connections
        self._available = []
        self._in_use = set()
        self._created_count = 0

        # Register cleanup
        atexit.register(self.close_all)

    @contextmanager
    def get_connection(self):
        """Get connection from pool with automatic return"""
        conn = self._acquire()
        try:
            yield conn
        finally:
            self._release(conn)

    def _acquire(self):
        """Get connection from pool"""
        # Reuse available connection
        if self._available:
            conn = self._available.pop()
            self._in_use.add(conn)
            return conn

        # Create new if under limit
        if self._created_count < self.max_connections:
            conn = self._create_connection()
            self._created_count += 1
            self._in_use.add(conn)
            return conn

        # Wait for available connection
        raise Exception("Connection pool exhausted")

    def _release(self, conn):
        """Return connection to pool"""
        self._in_use.discard(conn)

        # Check if connection is still healthy
        if self._is_healthy(conn):
            self._available.append(conn)
        else:
            # Close unhealthy connection
            try:
                conn.close()
            except:
                pass
            self._created_count -= 1

    def _is_healthy(self, conn):
        """Check if connection is still usable"""
        try:
            conn.ping()
            return True
        except:
            return False

    def close_all(self):
        """Close all connections"""
        print("Closing all connections...")

        all_conns = list(self._available) + list(self._in_use)
        for conn in all_conns:
            try:
                conn.close()
            except Exception as e:
                print(f"Error closing connection: {e}")

        self._available.clear()
        self._in_use.clear()
        self._created_count = 0

# Usage
pool = ConnectionPool(max_connections=10)

def process_message(message):
    with pool.get_connection() as conn:
        conn.send(message)
    # Connection automatically returned to pool
```

---

## Issue 3: Silent Failures from Improper Error Handling

### Symptoms
- Messages disappearing without errors
- Inconsistent processing results
- No errors in logs but messages not processed
- Acknowledgments sent despite processing failures

### Diagnostic Steps

#### 3.1: Error Detection Audit

```python
# error_handling_audit.py
import ast
import os

class ErrorHandlingAuditor(ast.NodeVisitor):
    """Audit error handling patterns in code"""

    def __init__(self):
        self.issues = []
        self.current_function = None

    def visit_FunctionDef(self, node):
        old_function = self.current_function
        self.current_function = node.name
        self.generic_visit(node)
        self.current_function = old_function

    def visit_Try(self, node):
        """Check try-except blocks"""
        for handler in node.handlers:
            # Check for bare except
            if handler.type is None:
                self.issues.append({
                    'type': 'bare_except',
                    'function': self.current_function,
                    'line': handler.lineno,
                    'severity': 'high',
                    'message': 'Bare except clause catches all exceptions'
                })

            # Check for pass in except
            if len(handler.body) == 1 and isinstance(handler.body[0], ast.Pass):
                self.issues.append({
                    'type': 'silent_except',
                    'function': self.current_function,
                    'line': handler.lineno,
                    'severity': 'critical',
                    'message': 'Exception silently swallowed with pass'
                })

            # Check for exception swallowing
            has_logging = any(
                isinstance(stmt, ast.Expr) and
                isinstance(stmt.value, ast.Call) and
                hasattr(stmt.value.func, 'attr') and
                stmt.value.func.attr in ['error', 'exception', 'warning']
                for stmt in handler.body
            )

            if not has_logging and not any(isinstance(s, ast.Raise) for s in handler.body):
                self.issues.append({
                    'type': 'unlogged_exception',
                    'function': self.current_function,
                    'line': handler.lineno,
                    'severity': 'high',
                    'message': 'Exception not logged or re-raised'
                })

        self.generic_visit(node)

def audit_error_handling(directory):
    """Audit all Python files in directory"""
    all_issues = []

    for root, dirs, files in os.walk(directory):
        for file in files:
            if file.endswith('.py'):
                filepath = os.path.join(root, file)
                try:
                    with open(filepath, 'r') as f:
                        tree = ast.parse(f.read(), filename=filepath)

                    auditor = ErrorHandlingAuditor()
                    auditor.visit(tree)

                    if auditor.issues:
                        print(f"\n{filepath}:")
                        for issue in auditor.issues:
                            print(f"  Line {issue['line']}: [{issue['severity']}] "
                                  f"{issue['message']}")
                        all_issues.extend(auditor.issues)

                except Exception as e:
                    print(f"Error processing {filepath}: {e}")

    print(f"\n\nTotal issues found: {len(all_issues)}")
    print(f"Critical: {sum(1 for i in all_issues if i['severity'] == 'critical')}")
    print(f"High: {sum(1 for i in all_issues if i['severity'] == 'high')}")

    return all_issues

# Usage
issues = audit_error_handling('./src')
```

#### 3.2: Message Loss Detection

```python
# message_loss_detector.py
import logging
from collections import defaultdict
import time

class MessageTracker:
    """Track messages through the system to detect losses"""

    def __init__(self):
        self.received = set()
        self.processed = set()
        self.failed = set()
        self.acknowledged = set()
        self.timestamps = {}

        # Periodic check for lost messages
        import threading
        self.check_thread = threading.Thread(
            target=self._periodic_check,
            daemon=True
        )
        self.check_thread.start()

    def mark_received(self, message_id):
        """Mark message as received"""
        self.received.add(message_id)
        self.timestamps[message_id] = {
            'received': time.time()
        }
        logging.info(f"Message received: {message_id}")

    def mark_processed(self, message_id):
        """Mark message as successfully processed"""
        self.processed.add(message_id)
        if message_id in self.timestamps:
            self.timestamps[message_id]['processed'] = time.time()
        logging.info(f"Message processed: {message_id}")

    def mark_failed(self, message_id, error):
        """Mark message as failed"""
        self.failed.add(message_id)
        if message_id in self.timestamps:
            self.timestamps[message_id]['failed'] = time.time()
        logging.error(f"Message failed: {message_id}, Error: {error}")

    def mark_acknowledged(self, message_id):
        """Mark message as acknowledged to queue"""
        self.acknowledged.add(message_id)
        if message_id in self.timestamps:
            self.timestamps[message_id]['acknowledged'] = time.time()
        logging.info(f"Message acknowledged: {message_id}")

    def _periodic_check(self):
        """Periodically check for issues"""
        while True:
            time.sleep(60)  # Check every minute
            self.check_for_issues()

    def check_for_issues(self):
        """Check for message losses and anomalies"""
        current_time = time.time()
        issues = []

        # Check 1: Received but not processed or failed
        stuck_messages = self.received - self.processed - self.failed
        for msg_id in stuck_messages:
            age = current_time - self.timestamps[msg_id]['received']
            if age > 300:  # 5 minutes
                issues.append({
                    'type': 'stuck_message',
                    'message_id': msg_id,
                    'age_seconds': age,
                    'details': 'Message received but never processed or failed'
                })

        # Check 2: Acknowledged but not processed
        bad_acks = self.acknowledged - self.processed
        for msg_id in bad_acks:
            issues.append({
                'type': 'premature_ack',
                'message_id': msg_id,
                'details': 'Message acknowledged without successful processing'
            })

        # Check 3: Processed but not acknowledged
        unacked = self.processed - self.acknowledged
        for msg_id in unacked:
            if msg_id in self.timestamps:
                age = current_time - self.timestamps[msg_id]['processed']
                if age > 60:  # 1 minute
                    issues.append({
                        'type': 'unacknowledged',
                        'message_id': msg_id,
                        'age_seconds': age,
                        'details': 'Message processed but not acknowledged'
                    })

        if issues:
            logging.warning(f"Found {len(issues)} message tracking issues:")
            for issue in issues:
                logging.warning(f"  {issue}")

        return issues

    def get_stats(self):
        """Get processing statistics"""
        return {
            'received': len(self.received),
            'processed': len(self.processed),
            'failed': len(self.failed),
            'acknowledged': len(self.acknowledged),
            'stuck': len(self.received - self.processed - self.failed),
            'success_rate': len(self.processed) / max(len(self.received), 1)
        }

# Global tracker
message_tracker = MessageTracker()

# Instrument your code
def consume_message(message):
    message_id = message['id']

    # Track receipt
    message_tracker.mark_received(message_id)

    try:
        # Process
        result = process_message(message)

        # Track success
        message_tracker.mark_processed(message_id)

        # Acknowledge
        acknowledge_message(message)
        message_tracker.mark_acknowledged(message_id)

    except Exception as e:
        # Track failure
        message_tracker.mark_failed(message_id, str(e))
        # Don't acknowledge
        raise
```

### Fix: Proper Error Handling

```python
# proper_error_handling.py
import logging
from enum import Enum
from dataclasses import dataclass
from typing import Optional

# Configure structured logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s [%(levelname)s] %(name)s: %(message)s'
)
logger = logging.getLogger(__name__)

class ProcessingResult(Enum):
    SUCCESS = "success"
    RETRYABLE_ERROR = "retryable_error"
    PERMANENT_ERROR = "permanent_error"

@dataclass
class ProcessingOutcome:
    result: ProcessingResult
    message_id: str
    error: Optional[Exception] = None
    should_acknowledge: bool = False
    should_retry: bool = False

# ❌ BAD: Silent failure
def process_message_bad(message):
    try:
        result = risky_operation(message)
        acknowledge(message)  # Ack even if risky_operation failed silently!
    except:
        pass  # SILENT FAILURE!

# ✅ GOOD: Proper error handling
def process_message_good(message) -> ProcessingOutcome:
    """Process message with comprehensive error handling"""
    message_id = message.get('id', 'unknown')

    try:
        logger.info(f"Processing message: {message_id}")

        # Validate message
        if not validate_message(message):
            logger.error(f"Invalid message format: {message_id}")
            return ProcessingOutcome(
                result=ProcessingResult.PERMANENT_ERROR,
                message_id=message_id,
                should_acknowledge=True,  # Don't retry invalid messages
                error=ValueError("Invalid message format")
            )

        # Process message
        result = risky_operation(message)

        logger.info(f"Successfully processed message: {message_id}")
        return ProcessingOutcome(
            result=ProcessingResult.SUCCESS,
            message_id=message_id,
            should_acknowledge=True
        )

    except ConnectionError as e:
        # Transient error - retry
        logger.warning(f"Connection error processing {message_id}: {e}")
        return ProcessingOutcome(
            result=ProcessingResult.RETRYABLE_ERROR,
            message_id=message_id,
            error=e,
            should_acknowledge=False,  # Don't ack, will retry
            should_retry=True
        )

    except ValueError as e:
        # Data error - don't retry
        logger.error(f"Data validation error for {message_id}: {e}")
        return ProcessingOutcome(
            result=ProcessingResult.PERMANENT_ERROR,
            message_id=message_id,
            error=e,
            should_acknowledge=True,  # Remove from queue
            should_retry=False
        )

    except Exception as e:
        # Unknown error - log extensively and retry conservatively
        logger.exception(f"Unexpected error processing {message_id}: {e}")
        return ProcessingOutcome(
            result=ProcessingResult.RETRYABLE_ERROR,
            message_id=message_id,
            error=e,
            should_acknowledge=False,
            should_retry=True
        )

# Message consumer with proper error handling
def consume_messages(queue):
    """Message consumer with proper error handling"""
    while True:
        try:
            message = queue.get(timeout=1.0)

            # Process with error handling
            outcome = process_message_good(message)

            # Handle outcome
            if outcome.should_acknowledge:
                try:
                    queue.acknowledge(message)
                    logger.info(f"Acknowledged message: {outcome.message_id}")
                except Exception as e:
                    logger.error(f"Failed to acknowledge {outcome.message_id}: {e}")
                    # Critical: message will be redelivered

            # Handle retries
            if outcome.should_retry:
                if message.get('retry_count', 0) < 3:
                    # Requeue with backoff
                    retry_message(message)
                else:
                    # Move to dead letter queue
                    send_to_dlq(message, outcome.error)
                    queue.acknowledge(message)  # Remove from main queue

            # Record metrics
            record_processing_metric(outcome)

        except queue.Empty:
            continue  # No messages, continue polling

        except KeyboardInterrupt:
            logger.info("Shutting down consumer...")
            break

        except Exception as e:
            logger.exception(f"Error in consumer loop: {e}")
            time.sleep(1)  # Brief pause before retrying
```

---

## Issue 4: Inefficient Connection Pooling

### Symptoms
- High connection creation rate
- Connection timeout errors under load
- Poor connection reuse
- Resource exhaustion

### Diagnostic Steps

#### 4.1: Connection Pool Analysis

```python
# connection_pool_analyzer.py
import time
from collections import defaultdict
import threading

class ConnectionPoolAnalyzer:
    """Analyze connection pool behavior"""

    def __init__(self):
        self.metrics = {
            'connections_created': 0,
            'connections_reused': 0,
            'connections_closed': 0,
            'pool_exhaustion_count': 0,
            'wait_times': [],
            'connection_lifetimes': {},
            'active_connections_history': []
        }
        self.lock = threading.Lock()

        # Start monitoring
        self.monitor_thread = threading.Thread(
            target=self._monitor_loop,
            daemon=True
        )
        self.monitor_thread.start()

    def record_connection_created(self, conn_id):
        with self.lock:
            self.metrics['connections_created'] += 1
            self.metrics['connection_lifetimes'][conn_id] = {
                'created': time.time(),
                'uses': 0
            }

    def record_connection_reused(self, conn_id):
        with self.lock:
            self.metrics['connections_reused'] += 1
            if conn_id in self.metrics['connection_lifetimes']:
                self.metrics['connection_lifetimes'][conn_id]['uses'] += 1

    def record_connection_closed(self, conn_id):
        with self.lock:
            self.metrics['connections_closed'] += 1
            if conn_id in self.metrics['connection_lifetimes']:
                lifetime = time.time() - \
                    self.metrics['connection_lifetimes'][conn_id]['created']
                uses = self.metrics['connection_lifetimes'][conn_id]['uses']
                del self.metrics['connection_lifetimes'][conn_id]

    def record_pool_exhaustion(self):
        with self.lock:
            self.metrics['pool_exhaustion_count'] += 1

    def record_wait_time(self, wait_seconds):
        with self.lock:
            self.metrics['wait_times'].append(wait_seconds)

    def _monitor_loop(self):
        """Continuous monitoring"""
        while True:
            time.sleep(10)
            self.print_report()

    def print_report(self):
        """Print analysis report"""
        with self.lock:
            total_created = self.metrics['connections_created']
            total_reused = self.metrics['connections_reused']
            total_closed = self.metrics['connections_closed']
            active = total_created - total_closed

            print("\n=== Connection Pool Analysis ===")
            print(f"Connections created: {total_created}")
            print(f"Connections reused: {total_reused}")
            print(f"Connections closed: {total_closed}")
            print(f"Active connections: {active}")

            if total_created > 0:
                reuse_ratio = total_reused / total_created
                print(f"Reuse ratio: {reuse_ratio:.2f}")

                if reuse_ratio < 5:
                    print("⚠️  LOW REUSE RATIO: Connections not being pooled effectively")

            if self.metrics['pool_exhaustion_count'] > 0:
                print(f"⚠️  Pool exhaustion events: {self.metrics['pool_exhaustion_count']}")

            if self.metrics['wait_times']:
                import numpy as np
                wait_times = self.metrics['wait_times']
                print(f"Wait time (avg): {np.mean(wait_times):.3f}s")
                print(f"Wait time (p95): {np.percentile(wait_times, 95):.3f}s")

# Instrument your connection pool
analyzer = ConnectionPoolAnalyzer()

class InstrumentedConnectionPool:
    def __init__(self, max_size=10):
        self.max_size = max_size
        self.available = []
        self.in_use = set()
        self.connection_counter = 0

    def acquire(self):
        wait_start = time.time()

        # Try to get available connection
        if self.available:
            conn = self.available.pop()
            conn_id = id(conn)
            analyzer.record_connection_reused(conn_id)
            self.in_use.add(conn)
            return conn

        # Create new if under limit
        if len(self.in_use) < self.max_size:
            conn = self._create_connection()
            conn_id = id(conn)
            analyzer.record_connection_created(conn_id)
            self.in_use.add(conn)
            return conn

        # Pool exhausted
        analyzer.record_pool_exhaustion()
        wait_time = time.time() - wait_start
        analyzer.record_wait_time(wait_time)
        raise Exception("Pool exhausted")

    def release(self, conn):
        self.in_use.discard(conn)
        if self._is_healthy(conn):
            self.available.append(conn)
        else:
            analyzer.record_connection_closed(id(conn))
            conn.close()
```

#### 4.2: Pool Size Optimization

```python
# optimal_pool_size_calculator.py

def calculate_optimal_pool_size(
    concurrent_requests: int,
    avg_request_duration_ms: float,
    requests_per_second: int
) -> dict:
    """
    Calculate optimal connection pool size

    Formula: pool_size = (requests_per_second * avg_duration_seconds) / 1000

    Example:
    - 1000 requests/sec
    - 50ms average duration
    - pool_size = (1000 * 0.05) = 50 connections
    """

    # Little's Law: L = λ * W
    # L = average number of items in system (pool size)
    # λ = arrival rate (requests/second)
    # W = average time in system (seconds)

    avg_duration_sec = avg_request_duration_ms / 1000
    theoretical_minimum = requests_per_second * avg_duration_sec

    # Add safety margin (20%)
    recommended = int(theoretical_minimum * 1.2)

    # Add burst capacity (2x)
    with_burst = recommended * 2

    return {
        'theoretical_minimum': int(theoretical_minimum),
        'recommended': recommended,
        'with_burst_capacity': with_burst,
        'explanation': f"At {requests_per_second} req/s with {avg_request_duration_ms}ms duration, "
                      f"need minimum {int(theoretical_minimum)} connections. "
                      f"Recommend {recommended} for safety, {with_burst} for burst handling."
    }

# Example
result = calculate_optimal_pool_size(
    concurrent_requests=100,
    avg_request_duration_ms=50,
    requests_per_second=1000
)
print(result)
```

### Fix: Optimized Connection Pool

```python
# optimized_connection_pool.py
from queue import Queue, Empty
import threading
import time
from contextlib import contextmanager

class OptimizedConnectionPool:
    """
    Optimized connection pool with:
    - Bounded size
    - Connection health checking
    - Idle connection cleanup
    - Graceful degradation
    """

    def __init__(
        self,
        create_connection_func,
        min_size=5,
        max_size=20,
        max_idle_time=300,
        health_check_interval=60
    ):
        self.create_connection = create_connection_func
        self.min_size = min_size
        self.max_size = max_size
        self.max_idle_time = max_idle_time

        # Queue of available connections
        self.available = Queue(maxsize=max_size)
        self.in_use = set()
        self.lock = threading.Lock()

        # Connection metadata
        self.connection_metadata = {}  # conn_id -> metadata

        # Pre-warm pool
        self._prewarm_pool()

        # Start background threads
        self._start_background_threads()

    def _prewarm_pool(self):
        """Create minimum number of connections upfront"""
        for _ in range(self.min_size):
            conn = self._create_new_connection()
            self.available.put(conn)

    def _create_new_connection(self):
        """Create and register new connection"""
        conn = self.create_connection()
        conn_id = id(conn)

        self.connection_metadata[conn_id] = {
            'created_at': time.time(),
            'last_used': time.time(),
            'use_count': 0,
            'errors': 0
        }

        return conn

    @contextmanager
    def get_connection(self, timeout=5.0):
        """
        Get connection from pool with automatic return

        Usage:
            with pool.get_connection() as conn:
                conn.execute(...)
        """
        conn = self._acquire(timeout)
        try:
            yield conn
        finally:
            self._release(conn)

    def _acquire(self, timeout=5.0):
        """Acquire connection from pool"""
        start_time = time.time()

        while True:
            # Try to get from available queue
            try:
                conn = self.available.get(timeout=0.1)

                # Verify connection is healthy
                if self._is_healthy(conn):
                    with self.lock:
                        self.in_use.add(conn)

                    conn_id = id(conn)
                    self.connection_metadata[conn_id]['last_used'] = time.time()
                    self.connection_metadata[conn_id]['use_count'] += 1

                    return conn
                else:
                    # Connection unhealthy, close and try again
                    self._close_connection(conn)
                    continue

            except Empty:
                # No available connections
                pass

            # Check if we can create new connection
            with self.lock:
                current_total = len(self.in_use) + self.available.qsize()

                if current_total < self.max_size:
                    # Create new connection
                    conn = self._create_new_connection()
                    self.in_use.add(conn)
                    return conn

            # Check timeout
            if time.time() - start_time > timeout:
                raise Exception(
                    f"Timeout acquiring connection after {timeout}s. "
                    f"Pool exhausted: {len(self.in_use)} in use, "
                    f"{self.available.qsize()} available"
                )

            # Brief sleep before retry
            time.sleep(0.01)

    def _release(self, conn):
        """Release connection back to pool"""
        with self.lock:
            self.in_use.discard(conn)

        # Check if connection is still healthy
        if self._is_healthy(conn):
            # Update metadata
            conn_id = id(conn)
            if conn_id in self.connection_metadata:
                self.connection_metadata[conn_id]['last_used'] = time.time()

            # Return to pool
            try:
                self.available.put_nowait(conn)
            except:
                # Queue full, close connection
                self._close_connection(conn)
        else:
            # Connection unhealthy, close it
            self._close_connection(conn)

    def _is_healthy(self, conn):
        """Check if connection is healthy"""
        try:
            # Ping or lightweight health check
            conn.ping()
            return True
        except:
            return False

    def _close_connection(self, conn):
        """Close and cleanup connection"""
        try:
            conn.close()
        except:
            pass

        conn_id = id(conn)
        if conn_id in self.connection_metadata:
            del self.connection_metadata[conn_id]

    def _start_background_threads(self):
        """Start background maintenance threads"""
        # Idle connection cleanup
        cleanup_thread = threading.Thread(
            target=self._cleanup_idle_connections,
            daemon=True
        )
        cleanup_thread.start()

    def _cleanup_idle_connections(self):
        """Periodically clean up idle connections"""
        while True:
            time.sleep(60)  # Check every minute

            current_time = time.time()
            connections_to_close = []

            # Get all available connections
            available_conns = []
            while True:
                try:
                    conn = self.available.get_nowait()
                    available_conns.append(conn)
                except Empty:
                    break

            # Check each connection
            for conn in available_conns:
                conn_id = id(conn)
                metadata = self.connection_metadata.get(conn_id)

                if not metadata:
                    connections_to_close.append(conn)
                    continue

                idle_time = current_time - metadata['last_used']

                # Close if idle too long and above minimum
                if idle_time > self.max_idle_time and \
                   len(available_conns) - len(connections_to_close) > self.min_size:
                    connections_to_close.append(conn)
                else:
                    # Keep connection, return to pool
                    self.available.put(conn)

            # Close idle connections
            for conn in connections_to_close:
                self._close_connection(conn)

    def get_stats(self):
        """Get pool statistics"""
        with self.lock:
            total = len(self.in_use) + self.available.qsize()
            return {
                'total_connections': total,
                'in_use': len(self.in_use),
                'available': self.available.qsize(),
                'utilization': len(self.in_use) / max(total, 1),
                'metadata': dict(self.connection_metadata)
            }

    def close_all(self):
        """Close all connections"""
        # Close in-use connections
        with self.lock:
            for conn in list(self.in_use):
                self._close_connection(conn)
            self.in_use.clear()

        # Close available connections
        while True:
            try:
                conn = self.available.get_nowait()
                self._close_connection(conn)
            except Empty:
                break

# Usage
def create_mq_connection():
    # Your connection creation logic
    return MessageQueueConnection(host='localhost', port=5672)

pool = OptimizedConnectionPool(
    create_connection_func=create_mq_connection,
    min_size=5,
    max_size=20
)

# Use in message processing
def process_message(message):
    with pool.get_connection() as conn:
        conn.send(message)
    # Connection automatically returned to pool
```

---

## Issue 5: Deadlocks in Multi-threaded Environments

### Symptoms
- Threads hanging indefinitely
- System becomes unresponsive
- No CPU usage but high thread count
- Lock wait timeouts

### Diagnostic Steps

#### 5.1: Deadlock Detection

```python
# deadlock_detector.py
import threading
import time
from collections import defaultdict
import sys

class DeadlockDetector:
    """
    Detect potential deadlocks by tracking lock acquisition order
    """

    def __init__(self):
        self.lock_graph = defaultdict(set)  # lock -> locks held when acquiring
        self.lock_owners = {}  # lock -> thread holding it
        self.thread_locks = defaultdict(set)  # thread -> locks held
        self.lock = threading.Lock()
        self.detection_enabled = True

        # Start detection thread
        self.detector_thread = threading.Thread(
            target=self._detect_deadlocks_periodically,
            daemon=True
        )
        self.detector_thread.start()

    def track_acquire(self, lock, lock_name):
        """Track lock acquisition"""
        if not self.detection_enabled:
            return

        thread_id = threading.current_thread().ident

        with self.lock:
            # Record what locks this thread currently holds
            current_locks = self.thread_locks[thread_id].copy()

            # Update graph: acquiring this lock while holding others
            for held_lock in current_locks:
                self.lock_graph[lock_name].add(held_lock)

            # Record ownership
            self.lock_owners[lock_name] = thread_id
            self.thread_locks[thread_id].add(lock_name)

    def track_release(self, lock, lock_name):
        """Track lock release"""
        if not self.detection_enabled:
            return

        thread_id = threading.current_thread().ident

        with self.lock:
            # Remove from thread's locks
            self.thread_locks[thread_id].discard(lock_name)

            # Remove ownership
            if lock_name in self.lock_owners:
                del self.lock_owners[lock_name]

    def _detect_cycles(self):
        """Detect cycles in lock graph (indicates potential deadlock)"""
        def has_cycle(node, visited, rec_stack):
            visited.add(node)
            rec_stack.add(node)

            for neighbor in self.lock_graph[node]:
                if neighbor not in visited:
                    if has_cycle(neighbor, visited, rec_stack):
                        return True
                elif neighbor in rec_stack:
                    return True

            rec_stack.remove(node)
            return False

        visited = set()
        rec_stack = set()

        for node in self.lock_graph:
            if node not in visited:
                if has_cycle(node, visited, rec_stack):
                    return True

        return False

    def _detect_deadlocks_periodically(self):
        """Periodically check for deadlocks"""
        while True:
            time.sleep(5)  # Check every 5 seconds

            with self.lock:
                if self._detect_cycles():
                    self._report_deadlock()

    def _report_deadlock(self):
        """Report detected deadlock"""
        print("\n" + "="*50)
        print("⚠️  POTENTIAL DEADLOCK DETECTED")
        print("="*50)

        print("\nLock dependency graph:")
        for lock, dependencies in self.lock_graph.items():
            if dependencies:
                print(f"  {lock} depends on {dependencies}")

        print("\nCurrent lock ownership:")
        for lock, thread in self.lock_owners.items():
            print(f"  {lock} held by thread {thread}")

        print("\nThread lock holdings:")
        for thread, locks in self.thread_locks.items():
            if locks:
                print(f"  Thread {thread} holds {locks}")

        print("="*50 + "\n")

        # Print stack traces
        self._print_thread_stacks()

    def _print_thread_stacks(self):
        """Print stack traces of all threads"""
        print("\nThread stack traces:")
        for thread_id, frame in sys._current_frames().items():
            print(f"\nThread {thread_id}:")
            import traceback
            traceback.print_stack(frame)

# Global detector
detector = DeadlockDetector()

class MonitoredLock:
    """Lock wrapper that tracks acquisitions"""

    def __init__(self, name):
        self.lock = threading.Lock()
        self.name = name

    def acquire(self, blocking=True, timeout=-1):
        detector.track_acquire(self.lock, self.name)
        return self.lock.acquire(blocking, timeout)

    def release(self):
        detector.track_release(self.lock, self.name)
        self.lock.release()

    def __enter__(self):
        self.acquire()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        self.release()

# Usage: Replace threading.Lock() with MonitoredLock()
lock_a = MonitoredLock("lock_a")
lock_b = MonitoredLock("lock_b")

def thread1():
    with lock_a:
        time.sleep(0.1)
        with lock_b:  # Acquires A then B
            print("Thread 1 working")

def thread2():
    with lock_b:
        time.sleep(0.1)
        with lock_a:  # Acquires B then A - POTENTIAL DEADLOCK!
            print("Thread 2 working")
```

#### 5.2: Thread Dump Analysis

```python
# thread_dump_analyzer.py
import threading
import sys
import traceback
from collections import Counter

def generate_thread_dump():
    """Generate comprehensive thread dump"""
    print("\n" + "="*70)
    print("THREAD DUMP")
    print("="*70)

    # Get all threads
    threads = threading.enumerate()
    print(f"\nTotal threads: {len(threads)}\n")

    # Get stack frames
    frames = sys._current_frames()

    # Analyze each thread
    thread_states = Counter()

    for thread in threads:
        print(f"\nThread: {thread.name} (ID: {thread.ident})")
        print(f"  Daemon: {thread.daemon}")
        print(f"  Alive: {thread.is_alive()}")

        # Get stack trace
        if thread.ident in frames:
            frame = frames[thread.ident]
            print("  Stack trace:")

            stack = traceback.extract_stack(frame)
            for filename, line_num, func_name, text in stack:
                print(f"    {filename}:{line_num} in {func_name}")
                if text:
                    print(f"      {text}")

            # Detect what thread is waiting on
            if 'lock' in str(stack).lower():
                thread_states['waiting_on_lock'] += 1
            elif 'queue' in str(stack).lower():
                thread_states['waiting_on_queue'] += 1
            elif 'sleep' in str(stack).lower():
                thread_states['sleeping'] += 1
            else:
                thread_states['running'] += 1
        else:
            thread_states['unknown'] += 1

    print("\n" + "="*70)
    print("THREAD STATES SUMMARY")
    print("="*70)
    for state, count in thread_states.items():
        print(f"  {state}: {count}")

    print("="*70 + "\n")

# Save to file
def save_thread_dump(filepath="thread_dump.txt"):
    """Save thread dump to file"""
    import sys
    from io import StringIO

    # Redirect stdout
    old_stdout = sys.stdout
    sys.stdout = buffer = StringIO()

    try:
        generate_thread_dump()
        output = buffer.getvalue()
    finally:
        sys.stdout = old_stdout

    # Write to file
    with open(filepath, 'w') as f:
        f.write(output)

    print(f"Thread dump saved to {filepath}")
    return filepath
```

### Fix: Deadlock Prevention

```python
# deadlock_prevention.py
import threading
from contextlib import contextmanager
import time

# Strategy 1: Lock Ordering
# Always acquire locks in the same order

class LockOrder:
    """Enforce consistent lock ordering"""

    def __init__(self):
        self.lock_priorities = {}
        self.next_priority = 0
        self.registration_lock = threading.Lock()

    def register_lock(self, lock, name):
        """Register lock with priority"""
        with self.registration_lock:
            if name not in self.lock_priorities:
                self.lock_priorities[name] = self.next_priority
                self.next_priority += 1

    @contextmanager
    def acquire_multiple(self, *locks):
        """Acquire multiple locks in priority order"""
        # Sort locks by priority
        lock_items = [(self.lock_priorities.get(name, 0), lock, name)
                      for lock, name in locks]
        lock_items.sort()

        # Acquire in order
        acquired = []
        try:
            for priority, lock, name in lock_items:
                lock.acquire()
                acquired.append(lock)

            yield

        finally:
            # Release in reverse order
            for lock in reversed(acquired):
                lock.release()

# Usage
lock_order = LockOrder()

lock_a = threading.Lock()
lock_b = threading.Lock()
lock_order.register_lock(lock_a, "account_lock")
lock_order.register_lock(lock_b, "transaction_lock")

def transfer_money(from_account, to_account, amount):
    """Safe money transfer without deadlock"""
    # Locks always acquired in same order
    with lock_order.acquire_multiple(
        (from_account.lock, f"account_{from_account.id}"),
        (to_account.lock, f"account_{to_account.id}")
    ):
        from_account.balance -= amount
        to_account.balance += amount

# Strategy 2: Lock Timeout
# Don't wait forever for locks

class TimeoutLock:
    """Lock with timeout to prevent deadlock"""

    def __init__(self, timeout=5.0):
        self.lock = threading.Lock()
        self.timeout = timeout

    @contextmanager
    def acquire_with_timeout(self):
        """Acquire lock with timeout"""
        acquired = self.lock.acquire(timeout=self.timeout)

        if not acquired:
            raise TimeoutError(f"Failed to acquire lock within {self.timeout}s")

        try:
            yield
        finally:
            self.lock.release()

# Usage
lock = TimeoutLock(timeout=5.0)

def process_with_timeout():
    try:
        with lock.acquire_with_timeout():
            # Critical section
            pass
    except TimeoutError:
        print("Lock acquisition timeout - potential deadlock")
        # Handle appropriately

# Strategy 3: Deadlock Detection and Recovery

class DeadlockAwareLock:
    """Lock that detects and recovers from deadlocks"""

    def __init__(self, name, timeout=10.0):
        self.lock = threading.Lock()
        self.name = name
        self.timeout = timeout
        self.owner = None

    @contextmanager
    def acquire_safe(self):
        """Acquire with deadlock detection"""
        thread_id = threading.current_thread().ident
        start_time = time.time()

        while True:
            acquired = self.lock.acquire(timeout=1.0)

            if acquired:
                self.owner = thread_id
                try:
                    yield
                finally:
                    self.owner = None
                    self.lock.release()
                break

            # Check timeout
            if time.time() - start_time > self.timeout:
                # Potential deadlock
                print(f"⚠️  Potential deadlock detected acquiring {self.name}")
                print(f"   Current owner: {self.owner}")
                print(f"   Waiting thread: {thread_id}")

                # Option 1: Raise exception
                raise DeadlockError(f"Deadlock detected on {self.name}")

                # Option 2: Break the deadlock (risky!)
                # self.lock.release()  # Force release

# Strategy 4: Lock-Free Data Structures

from queue import Queue
from threading import local

class LockFreeCounter:
    """Lock-free counter using thread-local storage"""

    def __init__(self):
        self.thread_local = local()
        self.global_count = 0
        self.sync_lock = threading.Lock()

    def increment(self):
        """Increment without locks (mostly)"""
        # Thread-local increment (no lock needed)
        if not hasattr(self.thread_local, 'count'):
            self.thread_local.count = 0
        self.thread_local.count += 1

    def get_total(self):
        """Get total count (requires lock)"""
        # Sync thread-local counts
        with self.sync_lock:
            # In real implementation, would collect from all threads
            return self.global_count

# Strategy 5: Message Passing (Actor Model)

class MessageBasedProcessor:
    """
    Avoid locks by using message passing
    Each processor has its own thread and queue
    """

    def __init__(self):
        self.queue = Queue()
        self.worker_thread = threading.Thread(
            target=self._worker_loop,
            daemon=True
        )
        self.worker_thread.start()

    def send_message(self, message):
        """Send message to processor"""
        self.queue.put(message)

    def _worker_loop(self):
        """Worker thread processes messages sequentially"""
        while True:
            message = self.queue.get()
            self._process_message(message)

    def _process_message(self, message):
        """Process message (no locks needed!)"""
        # All state modifications happen in single thread
        # No concurrent access, no locks needed
        pass

# Usage: Instead of shared state with locks
# Use message passing between processors
processor_a = MessageBasedProcessor()
processor_b = MessageBasedProcessor()

# Send messages instead of calling methods directly
processor_a.send_message({'type': 'transfer', 'to': processor_b, 'amount': 100})
```

---

## Systematic Debugging Workflow

### Phase 1: Reproduce the Issue (1-2 hours)

```bash
#!/bin/bash
# reproduce_issue.sh

echo "Step 1: Generate high load"

# Start message producers
for i in {1..10}; do
    python message_producer.py --rate 1000 &
done

# Monitor system
./collect_metrics.sh &

# Wait for degradation
echo "Waiting for performance degradation..."
sleep 300  # 5 minutes

# Capture state
echo "Capturing system state..."
./capture_thread_dump.sh
./capture_memory_snapshot.sh

echo "Issue reproduction complete. Check logs in ./debug_*"
```

### Phase 2: Isolate the Root Cause (2-4 hours)

```python
# systematic_elimination.py

class IssueCategory(Enum):
    RACE_CONDITION = 1
    MEMORY_LEAK = 2
    ERROR_HANDLING = 3
    CONNECTION_POOL = 4
    DEADLOCK = 5

def systematic_diagnosis():
    """
    Systematically eliminate issue categories
    """
    results = {}

    # Test 1: Single-threaded processing
    print("Test 1: Single-threaded processing...")
    single_thread_result = run_single_threaded_test()
    results['single_threaded'] = single_thread_result

    if single_thread_result['degradation']:
        print("  ✓ Issue exists in single-threaded mode")
        print("  → Likely NOT a race condition or deadlock")
    else:
        print("  ✓ Issue only in multi-threaded mode")
        print("  → Likely race condition or deadlock")

    # Test 2: Memory growth over time
    print("\nTest 2: Memory growth test...")
    memory_result = run_memory_growth_test()
    results['memory_growth'] = memory_result

    if memory_result['growth_rate'] > 0.1:  # >10% growth
        print(f"  ✓ Memory growing at {memory_result['growth_rate']*100:.1f}%/min")
        print("  → Likely memory leak")
    else:
        print("  ✓ Memory stable")
        print("  → NOT a memory leak")

    # Test 3: Connection pool stress
    print("\nTest 3: Connection pool test...")
    pool_result = test_connection_pool()
    results['connection_pool'] = pool_result

    if pool_result['exhaustion_events'] > 0:
        print(f"  ✓ Pool exhausted {pool_result['exhaustion_events']} times")
        print("  → Connection pool issue")
    else:
        print("  ✓ Pool functioning normally")
        print("  → NOT a pool issue")

    # Test 4: Error rate analysis
    print("\nTest 4: Error analysis...")
    error_result = analyze_error_logs()
    results['errors'] = error_result

    if error_result['silent_failures'] > 0:
        print(f"  ✓ {error_result['silent_failures']} silent failures detected")
        print("  → Error handling issue")
    else:
        print("  ✓ All errors logged")
        print("  → NOT error handling issue")

    # Test 5: Lock contention
    print("\nTest 5: Lock contention test...")
    lock_result = measure_lock_contention()
    results['lock_contention'] = lock_result

    if lock_result['avg_wait_time'] > 0.1:  # >100ms
        print(f"  ✓ High lock wait time: {lock_result['avg_wait_time']*1000:.1f}ms")
        print("  → Likely lock contention or deadlock")
    else:
        print("  ✓ Low lock contention")
        print("  → NOT a locking issue")

    # Summarize findings
    print("\n" + "="*50)
    print("DIAGNOSIS SUMMARY")
    print("="*50)

    likely_causes = []

    if not single_thread_result['degradation'] and results['lock_contention']['avg_wait_time'] > 0.1:
        likely_causes.append(IssueCategory.RACE_CONDITION)

    if memory_result['growth_rate'] > 0.1:
        likely_causes.append(IssueCategory.MEMORY_LEAK)

    if error_result['silent_failures'] > 0:
        likely_causes.append(IssueCategory.ERROR_HANDLING)

    if pool_result['exhaustion_events'] > 0:
        likely_causes.append(IssueCategory.CONNECTION_POOL)

    if lock_result['deadlock_detected']:
        likely_causes.append(IssueCategory.DEADLOCK)

    print(f"\nLikely root causes: {[c.name for c in likely_causes]}")

    return likely_causes
```

### Phase 3: Apply Targeted Fixes (2-8 hours)

```python
# apply_fixes.py

def apply_fixes_incrementally(issues):
    """
    Apply fixes one at a time and verify
    """
    baseline = measure_baseline_performance()

    print(f"Baseline performance: {baseline}")

    for issue in issues:
        print(f"\nApplying fix for {issue.name}...")

        # Apply fix
        apply_fix(issue)

        # Run tests
        new_performance = measure_baseline_performance()

        # Compare
        improvement = calculate_improvement(baseline, new_performance)

        print(f"Performance after fix: {new_performance}")
        print(f"Improvement: {improvement}%")

        if improvement > 10:
            print(f"  ✓ Significant improvement! Keep this fix.")
        else:
            print(f"  ✗ No significant improvement. Revert fix.")
            revert_fix(issue)

def apply_fix(issue):
    """Apply specific fix based on issue type"""
    if issue == IssueCategory.RACE_CONDITION:
        # Add proper locking
        add_thread_synchronization()

    elif issue == IssueCategory.MEMORY_LEAK:
        # Fix connection closing
        add_resource_cleanup()

    elif issue == IssueCategory.ERROR_HANDLING:
        # Improve error handling
        add_comprehensive_error_handling()

    elif issue == IssueCategory.CONNECTION_POOL:
        # Optimize pool
        reconfigure_connection_pool()

    elif issue == IssueCategory.DEADLOCK:
        # Fix deadlock
        implement_lock_ordering()
```

---

## Root Cause Analysis Framework

### 5 Whys Technique

```
Problem: Message queue performance degrades under load

Why? Messages are being processed slowly
  ↓
Why? Many threads are waiting
  ↓
Why? Threads are blocked on locks
  ↓
Why? Same lock being acquired by all consumer threads
  ↓
Why? Shared counter being incremented with lock for each message
  ↓
ROOT CAUSE: Inefficient synchronization around shared counter

Solution: Use lock-free counter or batch updates
```

### Fishbone Diagram

```
Message Queue Performance Degradation
             │
        ┌────┴────┐
        │         │
    Threading  Resources
        │         │
        ├─ Race conditions
        ├─ Deadlocks          ├─ Connection leaks
        ├─ Lock contention    ├─ Memory leaks
        │                     ├─ Pool exhaustion
        │                     │
    Code Quality         Configuration
        │                     │
        ├─ Error swallowing   ├─ Pool size too small
        ├─ Missing cleanup    ├─ Timeout too short
        └─ Poor logging       └─ Wrong threading model
```

---

## Solutions and Remediation

### Quick Wins (Can implement immediately)

1. **Add comprehensive logging**
```python
# Before
def process_message(msg):
    result = do_something(msg)
    return result

# After
def process_message(msg):
    logger.info(f"Processing message {msg.id}")
    try:
        result = do_something(msg)
        logger.info(f"Successfully processed {msg.id}")
        return result
    except Exception as e:
        logger.error(f"Failed to process {msg.id}: {e}", exc_info=True)
        raise
```

2. **Add connection pool monitoring**
```python
# Add metrics
pool_stats = pool.get_stats()
metrics.gauge('pool.size', pool_stats['total'])
metrics.gauge('pool.available', pool_stats['available'])
metrics.gauge('pool.in_use', pool_stats['in_use'])
```

3. **Set resource limits**
```python
# Limit max threads
max_workers = min(os.cpu_count() * 2, 32)
executor = ThreadPoolExecutor(max_workers=max_workers)

# Limit connection pool
pool = ConnectionPool(
    min_size=5,
    max_size=20,  # Don't let it grow unbounded
    max_idle_time=300
)
```

### Medium-term Fixes (1-2 weeks)

1. **Refactor to reduce shared state**
2. **Implement proper connection pooling**
3. **Add circuit breakers**
4. **Improve error handling throughout**
5. **Add comprehensive monitoring**

### Long-term Improvements (1-3 months)

1. **Migrate to async/await (eliminate threads)**
2. **Implement distributed tracing**
3. **Add chaos engineering tests**
4. **Build automated performance regression tests**
5. **Consider architectural changes (e.g., actor model)**

---

## Prevention and Monitoring

### Continuous Monitoring

```python
# monitoring.py
from prometheus_client import Counter, Histogram, Gauge

# Message processing metrics
messages_processed = Counter('messages_processed_total', 'Total messages processed', ['status'])
processing_time = Histogram('message_processing_seconds', 'Message processing time')
queue_depth = Gauge('queue_depth', 'Current queue depth')

# Connection pool metrics
pool_size = Gauge('connection_pool_size', 'Total connections in pool')
pool_available = Gauge('connection_pool_available', 'Available connections')
pool_wait_time = Histogram('connection_pool_wait_seconds', 'Time waiting for connection')

# Thread metrics
active_threads = Gauge('active_threads', 'Number of active threads')
thread_exceptions = Counter('thread_exceptions_total', 'Total thread exceptions')

# Memory metrics
memory_usage = Gauge('memory_usage_bytes', 'Current memory usage')
gc_collections = Counter('gc_collections_total', 'Total garbage collections', ['generation'])
```

### Automated Alerting

```yaml
# prometheus_alerts.yml
groups:
  - name: message_queue
    rules:
      # High error rate
      - alert: HighMessageErrorRate
        expr: rate(messages_processed_total{status="error"}[5m]) / rate(messages_processed_total[5m]) > 0.05
        for: 5m
        annotations:
          summary: "High message processing error rate"

      # Memory leak
      - alert: MemoryLeak
        expr: rate(memory_usage_bytes[30m]) > 1048576  # 1MB/30min growth
        for: 1h
        annotations:
          summary: "Potential memory leak detected"

      # Connection pool exhaustion
      - alert: ConnectionPoolExhausted
        expr: connection_pool_available == 0
        for: 2m
        annotations:
          summary: "Connection pool exhausted"

      # High queue depth
      - alert: HighQueueDepth
        expr: queue_depth > 10000
        for: 10m
        annotations:
          summary: "Queue depth is very high"
```

### Performance Testing

```python
# load_test.py
import locust
from locust import HttpUser, task, between

class MessageQueueUser(locust.HttpUser):
    wait_time = between(0.1, 0.5)

    @task
    def send_message(self):
        self.client.post("/messages", json={
            "content": "test message",
            "priority": "normal"
        })

# Run: locust -f load_test.py --host=http://localhost:8080
```

---

## Summary Checklist

### Pre-Production Checklist

- [ ] All exceptions are logged with context
- [ ] All resources (connections, files) are closed in finally blocks
- [ ] Connection pool has reasonable size limits
- [ ] Thread pool has max workers limit
- [ ] Lock ordering is documented and enforced
- [ ] All locks have timeouts
- [ ] Comprehensive metrics are exported
- [ ] Alerting is configured
- [ ] Load testing has been performed
- [ ] Memory profiling shows no leaks
- [ ] Thread dump analysis shows no deadlocks
- [ ] Error handling has been audited
- [ ] Graceful shutdown is implemented
- [ ] Circuit breakers are in place for external dependencies
- [ ] Documentation is up to date

### Debugging Toolkit

Essential tools to have ready:
- Memory profiler (memory_profiler, tracemalloc)
- Thread debugger (py-spy, jstack)
- Connection monitor (netstat, lsof)
- System monitor (htop, vmstat)
- Log aggregation (ELK, Grafana Loki)
- Metrics collection (Prometheus)
- Distributed tracing (Jaeger, Zipkin)

This comprehensive plan provides a systematic approach to debugging message queue performance issues under high load.
