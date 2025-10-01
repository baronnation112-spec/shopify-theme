# Shopify Theme

![Deploy pipeline](https://img.shields.io/badge/deploy-ready-blue)

This repository contains a Shopify Online Store 2.0 theme.

## Required GitHub Actions secrets

The deploy workflow expects the following secrets to be configured in the repository settings under **Settings > Secrets and variables > Actions**:

- `SHOPIFY_STORE_DOMAIN` - the myshopify.com domain of the store (e.g. `example-store.myshopify.com`).
- `SHOPIFY_ADMIN_API_ACCESS_TOKEN` - private Admin API access token with Theme access.
- `DEV_THEME_ID` - numeric ID of the unpublished development theme that receives preview deployments.

