## Cleanup local branches except main and feature/task-1-partner-api-keys-migration
git branch | grep -v "main" | grep -v "feature/task-1-partner-api-keys-migration" | xargs -r git branch -D
