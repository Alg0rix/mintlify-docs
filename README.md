# Nano Studio Documentation

Complete documentation for Nano Studio's AI-powered image transformation platform.

This documentation provides comprehensive guides for using Nano Studio's AI capabilities including:

- Image transformation tutorials
- API reference documentation
- Template guides and examples
- User and developer resources
- Support and troubleshooting information

**[Visit Nano Studio](https://nanostudio.cloud)**

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview documentation changes locally:

```bash
npm i -g mint
```

Run the following command at the root of your documentation, where your `docs.json` is located:

```bash
mint dev
```

View your local preview at `http://localhost:3000`.

## Publishing Changes

Install the Mintlify GitHub app from your [dashboard](https://dashboard.mintlify.com/settings/organization/github-app) to automatically deploy changes from your repository to your docs site. Changes are deployed to production automatically after pushing to your default branch.

## Need Help?

### Troubleshooting

- If your dev environment isn't running: Run `mint update` to ensure you have the latest CLI version
- If a page shows a 404 error: Verify you're running in a directory with a valid `docs.json` file
- If API documentation doesn't appear: Check your OpenAPI file formatting

### Resources

- [Nano Studio Website](https://nanostudio.cloud)
- [Mintlify Documentation](https://mintlify.com/docs)
- [Contact Support](mailto:support@nanostudio.cloud)
