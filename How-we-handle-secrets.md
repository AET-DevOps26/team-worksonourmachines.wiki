# Local development
.env.dist is the template committed to the repo. It lists every secret with an empty value.

## To set up locally:


``cp .env.dist .env``

then fill in .env with your actual values
.env is gitignored and must never be committed.

# CI (GitHub Actions)
Secrets are stored in GitHub → repo Settings → Secrets and variables → Actions. They are never written to any file.

## To reference a secret in a workflow:


- name: Test
  env:
    OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
  run: make test
The current CI workflow does not inject OPENAI_API_KEY because the existing tests only hit the /health endpoint and do not call OpenAI. When integration tests that call the AI are added, the secret must be added to GitHub settings and referenced in the workflow as shown above.

# Kubernetes
Secrets in Kubernetes are stored as Secret resources and injected into pods as environment variables. This is covered in the Rancher/K8s setup page. Not yet implemented.

# Rules
Never hardcode a secret in source code or a Dockerfile
Never commit a .env file
When a new secret is introduced: add it (empty) to .env.dist, add it to GitHub Actions secrets, and document it here