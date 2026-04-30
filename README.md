# Getting Started with Syncfusion Vue Toolbar Components in Vue 3

**Repository Description**  
This project demonstrates how to integrate and use the Syncfusion Vue Toolbar component in a Vue 3 application. It explains how to install required packages, register the Toolbar component, configure toolbar items, and run the application.

This sample focuses on configuring the Toolbar component using the Essential JS 2 Vue navigation package and illustrates common setup steps required for rendering the Toolbar in Vue 3.

## Project Overview
The purpose of this project is to help developers understand how to use the Syncfusion Vue Toolbar component in a Vue 3 environment. It provides a step‑by‑step guide to installing dependencies, registering components, and rendering a toolbar with configurable items.

## Features
- Integration of Syncfusion Vue Toolbar component  
- Registration of toolbar items using child directives  
- Support for customizable toolbar items and icons  
- Vue 3‑based configuration using Essential JS 2 packages  

## Prerequisites
- Node.js  
- Vue 3  
- A code editor such as Visual Studio Code

## Quick Start
- Clone the repository
  ```bash
  git clone https://github.com/SyncfusionExamples/vue3-toolbar-getting-started.git
  ```
- Install dependencies: `npm install`.
- Run the application: `npm run serve`.
- View the app: Open `http://localhost:8080/` in your browser to see the Syncfusion Vue Toolbar in action.

## Installation

### Adding Syncfusion Toolbar package
All Essential JS 2 Vue packages are published in the npm registry. Install the Toolbar package using the following command:
```bash
npm install @syncfusion/ej2-vue-navigations --save
```
### Configuration
**Adding Syncfusion Vue Toolbar in the Application**
- After installing the required packages, follow the steps below to configure the Toolbar component.
  1. Import the Toolbar component
  2. Register the Toolbar and its child directives
  ```
  import { ToolbarComponent, ItemDirective, ItemsDirective } from "@syncfusion/ej2-vue-navigations";

  export default {
    name: "App",
    components: {
      "ejs-toolbar": ToolbarComponent,
      "e-items": ItemsDirective,
      "e-item": ItemDirective
    }
  };
  ```
- ItemDirective is used to define individual toolbar items.
  1. Add the component definition in the template section
  2. Add required CSS references
  3. Add custom styles for toolbar icons if needed
### Running the Application
Run the application using the following command:
```bash
npm run serve
```
Navigate to the URL shown in the terminal to view the Toolbar component rendered in the browser.

## Documentation
- General Syncfusion documentation:<br>
https://help.syncfusion.com/
- Vue Introduction:<br>
https://ej2.syncfusion.com/vue/documentation/introduction
- Vue Toolbar Getting Started:<br>
https://ej2.syncfusion.com/vue/documentation/toolbar/getting-started-vue-3

## Troubleshooting
- Ensure Vue 3 and Node.js are installed correctly.
- Verify all required CSS files are included.
- Restart the development server if the toolbar does not render.
- Check the browser console for runtime errors.

## Support
For API references and advanced configuration options, refer to the Syncfusion Vue documentation links above.