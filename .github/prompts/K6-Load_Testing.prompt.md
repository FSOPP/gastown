---
description: "Load testing expertise prompt covering K6 performance tests (soak, peak, stress), Go benchmarks, and comprehensive NFR verification for API and system load testing."
---

# Load Testing Expertise (K6 + Go Benchmarks)

## Scope
This prompt provides load testing knowledge for verifying non-functional requirements using K6 for HTTP/API load tests and Go's built-in benchmark framework for component-level performance testing.

## Test Types & When to Use

| Test Type | Purpose | Duration | Load Pattern | K6 Executor |
|-----------|---------|----------|-------------|-------------|
| **Smoke** | Verify basic functionality under minimal load | 1-2 min | 1-2 VUs | `constant-vus` |
| **Soak** | Detect memory leaks, performance degradation | 30-60 min | Steady 10-20 VUs | `constant-vus` |
| **Peak** | Validate system handles expected peak traffic | 10-15 min | Ramp → Hold → Ramp down | `ramping-vus` |
| **Stress** | Find breaking point and observe degradation | 20-30 min | Ramp beyond capacity | `ramping-vus` |
| **Spike** | Test sudden traffic burst recovery | 5-10 min | 0 → Max → 0 quickly | `ramping-vus` |
| **Breakpoint** | Find maximum capacity | Until failure | Linear ramp forever | `ramping-arrival-rate` |

## K6 Test Templates

### 1. Smoke Test
```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
    vus: 1,
    duration: '1m',
    thresholds: {
        http_req_duration: ['p(99)<1500'],
        http_req_failed: ['rate<0.01'],
    },
};

export default function () {
    const res = http.get(`${__ENV.BASE_URL}/health`);
    check(res, {
        'status is 200': (r) => r.status === 200,
        'response time < 1s': (r) => r.timings.duration < 1000,
    });
}
```

### 2. Soak Test
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend, Counter } from 'k6/metrics';

const responseTime = new Trend('custom_response_time');
const errorCount = new Counter('custom_errors');

export const options = {
    scenarios: {
        soak: {
            executor: 'constant-vus',
            vus: 15,
            duration: '30m',
        },
    },
    thresholds: {
        http_req_duration: ['p(95)<500', 'p(99)<1000'],
        http_req_failed: ['rate<0.01'],
        custom_response_time: ['avg<300'],
        custom_errors: ['count<10'],
    },
};

export default function () {
    const endpoints = [
        '/api/v1/health',
        '/api/v1/status',
        '/api/v1/agents',
    ];
    
    for (const endpoint of endpoints) {
        const res = http.get(`${__ENV.BASE_URL}${endpoint}`);
        
        check(res, {
            [`${endpoint} status 200`]: (r) => r.status === 200,
            [`${endpoint} time < 500ms`]: (r) => r.timings.duration < 500,
        });
        
        responseTime.add(res.timings.duration);
        if (res.status !== 200) {
            errorCount.add(1);
        }
    }
    
    sleep(1); // 1 request/sec per VU
}
```

### 3. Peak Test
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
    scenarios: {
        peak: {
            executor: 'ramping-vus',
            startVUs: 0,
            stages: [
                { duration: '2m', target: 10 },   // warm up
                { duration: '3m', target: 50 },    // ramp to peak
                { duration: '5m', target: 50 },    // hold peak
                { duration: '2m', target: 10 },    // ramp down
                { duration: '1m', target: 0 },     // cool down
            ],
        },
    },
    thresholds: {
        http_req_duration: ['p(95)<800', 'p(99)<1500'],
        http_req_failed: ['rate<0.05'],     // 5% error rate acceptable at peak
    },
};

export default function () {
    const payload = JSON.stringify({
        type: 'MERGE_READY',
        convoy_id: `test-${__VU}-${__ITER}`,
    });
    
    const params = {
        headers: { 'Content-Type': 'application/json' },
    };
    
    const res = http.post(`${__ENV.BASE_URL}/api/v1/protocol`, payload, params);
    
    check(res, {
        'status is 200 or 202': (r) => r.status === 200 || r.status === 202,
        'has response body': (r) => r.body.length > 0,
    });
    
    sleep(0.5);
}
```

### 4. Stress Test
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const failRate = new Rate('failed_requests');

export const options = {
    scenarios: {
        stress: {
            executor: 'ramping-vus',
            startVUs: 0,
            stages: [
                { duration: '2m', target: 20 },    // below normal
                { duration: '3m', target: 50 },    // normal load
                { duration: '3m', target: 100 },   // above normal
                { duration: '5m', target: 150 },   // stress level
                { duration: '3m', target: 200 },   // breaking point
                { duration: '5m', target: 200 },   // hold at stress
                { duration: '5m', target: 0 },     // recovery
            ],
        },
    },
    thresholds: {
        http_req_duration: ['p(95)<2000'],   // relaxed for stress
        failed_requests: ['rate<0.15'],       // 15% acceptable at stress
    },
};

export default function () {
    const res = http.get(`${__ENV.BASE_URL}/api/v1/convoy/list`);
    
    const passed = check(res, {
        'status is not 5xx': (r) => r.status < 500,
        'response time < 2s': (r) => r.timings.duration < 2000,
    });
    
    failRate.add(!passed);
    sleep(0.3);
}
```

### 5. Spike Test
```javascript
export const options = {
    scenarios: {
        spike: {
            executor: 'ramping-vus',
            startVUs: 0,
            stages: [
                { duration: '30s', target: 5 },     // baseline
                { duration: '10s', target: 100 },    // spike!
                { duration: '1m', target: 100 },     // hold spike
                { duration: '10s', target: 5 },      // drop back
                { duration: '2m', target: 5 },       // recovery observation
                { duration: '30s', target: 0 },      // cleanup
            ],
        },
    },
    thresholds: {
        http_req_duration: ['p(99)<3000'],    // very relaxed during spike
        http_req_failed: ['rate<0.20'],       // some failures expected
    },
};
```

## Go Benchmark Patterns

### Component-Level Performance
```go
func BenchmarkRefinery_ProcessBatch(b *testing.B) {
    mgr := setupBenchRefinery(b)
    batch := generateBatch(100) // 100 items
    
    b.ResetTimer()
    b.ReportAllocs()
    
    for i := 0; i < b.N; i++ {
        err := mgr.ProcessBatch(context.Background(), batch)
        if err != nil {
            b.Fatal(err)
        }
    }
}

func BenchmarkMail_Route(b *testing.B) {
    router := setupBenchRouter(b)
    msg := generateMessage()
    
    b.ResetTimer()
    b.ReportAllocs()
    
    for i := 0; i < b.N; i++ {
        _, err := router.Route(context.Background(), msg)
        if err != nil {
            b.Fatal(err)
        }
    }
}

// Size variants
func BenchmarkProtocol_Parse(b *testing.B) {
    for _, size := range []int{10, 100, 1000, 10000} {
        b.Run(fmt.Sprintf("payload-%d-bytes", size), func(b *testing.B) {
            data := generatePayload(size)
            b.ResetTimer()
            for i := 0; i < b.N; i++ {
                _, _ = protocol.Parse(data)
            }
        })
    }
}
```

### Memory Profiling
```bash
# Generate memory profile
go test -bench=BenchmarkRefinery -memprofile=mem.prof ./internal/refinery/

# Analyze
go tool pprof -top mem.prof
go tool pprof -http=:8080 mem.prof  # web UI
```

### CPU Profiling
```bash
# Generate CPU profile
go test -bench=BenchmarkProtocol -cpuprofile=cpu.prof ./internal/protocol/

# Analyze hot paths
go tool pprof -top cpu.prof
go tool pprof -http=:8080 cpu.prof
```

## NFR Verification Matrix

| NFR Category | Metric | Target | Test Type | Tool |
|-------------|--------|--------|-----------|------|
| **Latency** | p95 response time | < 500ms | Peak test | K6 |
| **Latency** | p99 response time | < 1000ms | Stress test | K6 |
| **Throughput** | Requests/sec at steady state | ≥ 100 RPS | Soak test | K6 |
| **Error Rate** | Failed requests at normal load | < 1% | Soak test | K6 |
| **Error Rate** | Failed requests at peak | < 5% | Peak test | K6 |
| **Stability** | Memory growth over time | < 10% increase | Soak test | K6 + Go pprof |
| **Recovery** | Time to recover from spike | < 30s | Spike test | K6 |
| **Capacity** | Max concurrent VUs before degradation | ≥ 50 | Stress test | K6 |
| **Component** | Operation latency | p50 < 1ms | Benchmark | go test -bench |
| **Component** | Allocations per operation | ≤ expected | Benchmark | go test -benchmem |

## K6 Execution Commands

```bash
# Install K6
brew install k6  # macOS
# or: go install go.k6.io/k6@latest

# Run tests
k6 run --env BASE_URL=http://localhost:8080 smoke-test.js
k6 run --env BASE_URL=http://localhost:8080 soak-test.js
k6 run --env BASE_URL=http://localhost:8080 peak-test.js
k6 run --env BASE_URL=http://localhost:8080 stress-test.js

# With JSON output for analysis
k6 run --out json=results.json smoke-test.js

# With InfluxDB for dashboards
k6 run --out influxdb=http://localhost:8086/k6 soak-test.js
```

## Test Results Analysis

### Pass/Fail Criteria
```
✅ PASS if ALL thresholds met
❌ FAIL if ANY threshold breached

Review:
1. p95/p99 latency trends — should be flat, not rising
2. Error rate trends — should be near-zero at normal load
3. Memory usage — should be stable during soak
4. VU active vs. VU iteration rate — detect bottlenecks
5. Response time distribution — look for bimodal distributions (indicates intermittent issues)
```

### Report Template
```markdown
## Load Test Report: [Feature/Endpoint]
**Date**: [date]
**Environment**: [staging/production]
**Version**: [git commit]

### Test Configuration
| Parameter | Value |
|-----------|-------|
| Test Type | [soak/peak/stress/spike] |
| Duration | [time] |
| Max VUs | [count] |
| Target RPS | [count] |

### Results
| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| p95 Latency | < 500ms | [value]ms | ✅/❌ |
| p99 Latency | < 1000ms | [value]ms | ✅/❌ |
| Error Rate | < 1% | [value]% | ✅/❌ |
| Throughput | ≥ 100 RPS | [value] RPS | ✅/❌ |
| Memory Growth | < 10% | [value]% | ✅/❌ |

### Observations
[Notable findings, anomalies, recommendations]

### Verdict
- [ ] All NFRs met — APPROVED
- [ ] Partial failures — CONDITIONAL (list conditions)
- [ ] Critical failures — BLOCKED (list blockers)
```
