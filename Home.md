Welcome to the dslModullandkarte wiki!


# Steps to Create Langium Project:

- <code>npm update -g</code>
- <code>npm list -g 
-- Be sure, you have +-- generator-langium@2.0.0

- <code>yo langium</code>
-- accept defaults

- <code>npm run serve</code>
-- starts the webserver on local machine


# Pre-requisite for tooling:

- UmLet
- drawio (https://app.diagrams.net/) as a wireframe tool
-


# Workflow for creating the application

## Using VS code editor
- open code editor in folder <code>.../mlk</code>
- open terminal within editor
- <code>npm run langium:generate</code>  // whenever grammar has changed
- <code>npm run build</code>
- <code>F5</code>  // or <code>Run > Start Debugging</code>   for invoking second VS code with extension
- change a file in <code>mlk/examples/</code> with suffix <code>.mlk</code>

## Using Web editor
- open code editor in folder <code>.../mlk</code>
- open terminal within editor
- <code>npm run langium:generate</code>  // whenever grammar has changed
- <code>npm run build:web</code>
- <code>npm run serve</code>  // server can be stopped via <code>CTR-D</code>
- open browser at <code>http://localhost:3000</code>  // or whatever is shown in log of last command

# Dos and Donts when contributing to this project

## Handling git

- for any modeling artefact (created by e.g. UmLet, drawio) always create a corresponding .pdf file for easy inspection


