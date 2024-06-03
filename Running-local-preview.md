To run a local preview of the documentation site, follow these steps:

## Steps to Run Local Preview

1. **Start the development server**

    Once the dependencies are installed, you can start the development server by running:

    ```bash
    npm run start:dev
    ```

    This command will start a local development server.

    ![Development Server](https://github.com/CompuTec/computec-docs/assets/21238816/cc9c6f8d-4b40-4a67-afd7-47513a0f514d)

2. **Open your browser**

    Open your browser and navigate to `http://localhost:3000`. You should see your Docusaurus documentation site running locally.

## Live Reload

Docusaurus supports live reloading, which means that any changes you make to the documentation files will automatically refresh in the browser. This feature allows you to see the impact of your changes in real-time.

## Troubleshooting

### Common Issues

1. **Port Already in Use**

    If you encounter an error indicating that the port is already in use, you can specify a different port by running:

    ```bash
    npm run start:dev -- --port 3001
    ```

2. **Installation Errors**

    Ensure all dependencies are correctly installed. You can try deleting the `node_modules` directory and reinstalling the dependencies:

    ```bash
    rm -rf node_modules
    npm install
    ```

### Viewing Logs

You can view the server logs in the terminal where you ran the development server command. These logs can help you diagnose issues and understand what the server is doing.

## Additional Resources

- [Docusaurus Official Documentation](https://docusaurus.io/docs)
- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Git Documentation](https://git-scm.com/doc)

By following these steps, you can easily run a local preview of the documentation site and ensure that your changes are correctly implemented before publishing them.
