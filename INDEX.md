# Index
| Case | Claim | Log |
|---|---|---|
| default_ripple_issuer_ok | issuer default | logs/run.log:2 |
| noripple_both_ok | both NoRipple user | logs/run.log:3 |
| ripple_enabled_problem | problem listed | logs/run.log:4 |
| issuer_noripple_problem | issuer problem | logs/run.log:5 |
| remediation_transactions | suggested tx | logs/run.log:6 |
| role_issuer | role parameter | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_noripple.py; sha256sum -c MANIFEST.sha256
