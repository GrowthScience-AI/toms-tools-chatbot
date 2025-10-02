# Netlify Deployment Guide

This guide will help you deploy the Toms Tools AI Chatbot to Netlify.

## Quick Deploy

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/GrowthScience-AI/toms-tools-chatbot)

## Manual Deployment Steps

### 1. Fork or Clone the Repository

1. Go to [https://github.com/GrowthScience-AI/toms-tools-chatbot](https://github.com/GrowthScience-AI/toms-tools-chatbot)
2. Click "Fork" to create your own copy, or clone it locally

### 2. Connect to Netlify

1. Log in to [Netlify](https://app.netlify.com/)
2. Click "New site from Git"
3. Choose GitHub and authorize Netlify
4. Select your forked repository

### 3. Configure Build Settings

Netlify should automatically detect the settings from `netlify.toml`, but verify:

- **Build command**: `pnpm run build`
- **Publish directory**: `dist`
- **Node version**: `18`

### 4. Set Environment Variables

In your Netlify site dashboard:

1. Go to **Site settings** → **Environment variables**
2. Add the following variable:
   - **Key**: `VITE_OPENAI_API_KEY`
   - **Value**: Your OpenAI API key

### 5. Deploy

1. Click "Deploy site"
2. Wait for the build to complete
3. Your chatbot will be live at the provided Netlify URL

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `VITE_OPENAI_API_KEY` | Your OpenAI API key for GPT integration | Yes |

## Build Configuration

The project includes a `netlify.toml` file with the following configuration:

```toml
[build]
  publish = "dist"
  command = "pnpm run build"

[build.environment]
  NODE_VERSION = "18"
  PNPM_VERSION = "8"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

## Troubleshooting

### Build Fails

1. Check that Node.js version is set to 18 in build settings
2. Verify that `VITE_OPENAI_API_KEY` environment variable is set
3. Check the build logs for specific error messages

### API Key Issues

1. Ensure your OpenAI API key is valid and has sufficient credits
2. Verify the environment variable name is exactly `VITE_OPENAI_API_KEY`
3. Check that the key has the necessary permissions for GPT-3.5-turbo

### CORS Issues

The application makes direct API calls to OpenAI from the browser. This is acceptable for demo purposes, but for production, consider:

1. Implementing a backend proxy to hide the API key
2. Using Netlify Functions for serverless API handling
3. Implementing rate limiting and usage monitoring

## Custom Domain

To use a custom domain:

1. Go to **Site settings** → **Domain management**
2. Click "Add custom domain"
3. Follow the DNS configuration instructions

## Security Considerations

- The API key is exposed in the client-side code when using environment variables
- For production use, consider implementing a backend service to proxy API calls
- Monitor your OpenAI usage to prevent unexpected charges
- Consider implementing user authentication and rate limiting

## Support

For deployment issues, check:
- [Netlify Documentation](https://docs.netlify.com/)
- [Vite Deployment Guide](https://vitejs.dev/guide/static-deploy.html)
- Project README.md for development setup
