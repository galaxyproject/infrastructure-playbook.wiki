Welcome to the infrastructure-playbook wiki!

# Quick Infra Commands:

## Sentry
Sentry is on galaxy06, and is controlled via supervisor.

To restart, use something like: `supervisorctl restart sentry:*` for everything, or a specific `sentry:workers` task if it is hung.