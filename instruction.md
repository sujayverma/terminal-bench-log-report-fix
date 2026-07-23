There is an Apache-style access log located at `/app/access.log`.

Analyze the log and generate a JSON report at `/app/report.json`.

Success criteria:

1. Count the total number of requests in the access log and store the value in the `total_requests` field.
2. Count the number of unique client IP addresses and store the value in the `unique_ips` field.
3. Determine the most frequently requested path and store the value in the `top_path` field.
4. Write the report as valid JSON to `/app/report.json`.

The output must be a JSON object containing exactly the fields `total_requests`, `unique_ips`, and `top_path`.