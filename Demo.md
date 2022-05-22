[Source Code](https://github.com/Hack3rz-Official/annotation-web-service/tree/develop/demo-frontend)

![Overview](./demo_overview.png)

## Description
The purpose of this demo is to display the capabilities of our Annotation Web Service to potential clients. An intuitive user interface abstracts the technicalities away from the user and lets them experience our service with real-world examples from code repositories. The demo frontend itself is a microservice that is quickly setup and accessible as a Docker container along the other microservices.

## Technologies
The following sections describe the technologies used in the Demo Frontend and reasons for their usage.

### Vue 3
We implemented the user interface with the [Vue](https://vuejs.org/) framework. This decision was driven by the prior experience with this technology and because it is well-fitted for implementing an interactive single-page application.

### Tailwind & DaisyUI
For quick scaffolding we leveraged the [Tailwind](https://tailwindcss.com/) framework in combination with UI components from the [DaisyUI](https://daisyui.com/) component library. Using these predefined components enabled us to quickly iterate between versions and smoothenend the developing experience.

## Folder Structure
We followed recommended practices from the NestJs documentation while developing the Web API.
The folder structure is as follows.

| Folder               | Description                                                                                                                                                                                               |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| src/views           | Folder where the main views can be found. Because the demo is a SPA, only one view (Home.vue) exists                                                       | 
| src/components       | As usual in Vue projects, elements of the main layout as well as re-usable components are organized in this folder                                               | 
| src/composables   | Helper scripts and JS files that can be imported in components are in this folder                                                                                                                             | 
| src/stores          | All the pinia stores can be found in here | 
| src/main.js         | Entry point for the Vue application                                                                                              
## Functionality

### Loading Files
Files can be loaded in two seperate ways: A fixed set of nine demo files (three each for Python, Java and Kotlin) can be loaded by clicking on the "Load Demo Files" button. The user can also load arbitrary files from a public Github repository by entering the corresponding URL and fetching the desired amount of files for a language.

### Highlighting
Requests for highlighting a file can be sent seperately for each file or alternatively all files can be highlighted at the same time by clicking on the "Highlight All" button. The status of the request is color-coded and information about the request time and the file size is indicated on the preview cards.

### Details & Edit
Upon clicking a preview card, the selected code file is openened in a modal in which the user can inspect the file in detail. Editing of the file and changing the programming languages is also possible and allows the user to experiment with the highlighting service.

![Detail](./demo_detail.png)

## Usage
Upon starting the Docker containers, the Demo frontend is accessible at port :8080 (e.g. `localhost:8080`)