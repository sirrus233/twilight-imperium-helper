https://twilight-imperium-tools.com

## Required

- Local `twilightimperium` AWS profile

## Develop

- `cd frontend && npm run build && npm start`

## Deploy

- Infra:
    - `cd infrastructure && npm run deploy`

- Frontend:
    - `cd frontend && npm run build`
    - Drag and drop changed `dist/` files into our S3 bucket, because we are low-tech here
    - Create a cache invalidation in CloudFront for `/*`
