## Background
AWS NLB target-group healthchecks come at your application at a high rate when `cross zone routing` is enabled.

## Netcat
Unsolved - target-group healthchecks don't like netcat.
This suggests they do more than just connect to your TCP port.

```bash
# -d close stdin
# -v verbose
# -w 5 sec timeout

nc -dv -w5 <port>
```

## Links
* https://github.com/open-guides/og-aws#alb-gotchas-and-limitations
