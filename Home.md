Welcome to the Hilary wiki!

```
# Set the base directory
RUN mkdir -p **/usr/src/**Hilary
WORKDIR /usr/src/Hilary

# Install 3akai-ux dependencies
RUN mkdir -p /usr/src/Hilary/3akai-ux/node_modules
COPY ./3akai-ux/node_modules /usr/src/Hilary/3akai-ux/node_modules/

COPY ./3akai-ux/package.json /usr/src/Hilary/3akai-ux/
RUN cd /usr/src/Hilary/3akai-ux && npm install

# Install hilary dependencies
RUN mkdir -p /usr/src/Hilary/node_modules
COPY ./node_modules/ /usr/src/Hilary/node_modules/

COPY package.json /usr/src/Hilary/
RUN cd /usr/src/Hilary && npm install
```
