This guide provides a comprehensive overview of how to make changes to the documentation, including an explanation of the directory structure and instructions on committing your changes.

## Directory Structure Overview

Understanding the directory structure of the project will help you navigate and make changes more efficiently. Here is the currently used structure:

```text
computec-docs/ 
├── .github/  
│ ├── workflows/  
│ │ └── deploy.yml   
├── docs/  
│ ├── appengine/  
│ │ ├── index.md  
│ │ └── ...  
│ ├── labels/
│ ├── pdc/
│ ├── processforce/
│ └── wms/  
├── src/  
│ ├── pages/  
│ │ ├── index.tsx  
│ │ └── ...  
│ └── css/  
│ ├── hooks/
│ ├── modules/
│ ├── components/
│ └── theme/ 
├── static/  
│ ├── img/  
│ │ ├── favicon.ico  
│ │ └── ...  
├── config/  
│ ├── docusaurus.base.ts
│ └──  ...
├── docs.ts 
├── docusaurus.multi.preview.ts  
├── docusaurus.multi.production.ts
├── .markdownlint.jsonc
├── algolia.config.json
├── crowdin.yml
├── babel.config.js
├── package.json
├── renovate.json
├── tsconfig.json
├── LICENSE
├── LICENSE-CODE
└── README.md  
```


### Key Directories and Files

- **`docs/`**: Contains documentation files written in Markdown.
- **`src/`**: Contains the source code for the site, including pages, custom styles, and theme swizzling.
- **`static/`**: Contains static assets like images and fonts.
- **`docusaurus.multi.{preview,production}.ts`**: The main configuration file for the Docusaurus site.
- **`docs.ts`**: Documentation spaces configuration.

## Editing an Existing Page

1. **Open the Markdown file**

    Navigate to the `docs` directory and open the file you want to edit.

2. **Make your changes**

    Edit the content using Markdown syntax.

3. **Save your changes**

    Save the file. If you are running the local preview server, your changes will automatically refresh in the browser.

## Committing Changes

After making changes to your documentation, you need to commit them to your Git repository. Follow these steps:

1. **Fork the repository**

    If you haven't already, fork the repository on GitHub to create your own copy.

2. **Clone your forked repository**

    Open a terminal and run:

    ```bash
    git clone https://github.com/your-username/computec-docs.git
    cd computec-docs
    ```

3. **Create a new branch**

    Create a new branch for your changes:

    ```bash
    git checkout -b your-branch-name
    ```

4. **Stage the changes**

    ```bash
    git add .
    ```

5. **Commit the changes**

    ```bash
    git commit -m "Describe your changes"
    ```

6. **Push the changes to your fork**

    ```bash
    git push origin your-branch-name
    ```

For more detailed instructions on using Git with Visual Studio Code, refer to the [Visual Studio Code documentation](https://code.visualstudio.com/docs/sourcecontrol/intro-to-git).

For a comprehensive Git tutorial, visit the [Git documentation](https://git-scm.com/docs/gittutorial).

## Additional Resources

- [Docusaurus Official Documentation](https://docusaurus.io/docs)
- [Markdown Guide](https://www.markdownguide.org/)

By following these steps, you can effectively make and commit changes to your documentation. If you have any questions or need further assistance, please refer to the additional resources or contact the project maintainers.
