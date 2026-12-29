# https://github.com/devcontainers/images/tree/main/src/typescript-node
FROM mcr.microsoft.com/devcontainers/typescript-node:26

# mise installs the tool versions pinned in mise.toml (Node and Zola)
RUN npm install -g @jdxcode/mise \
  && echo 'eval "$(mise activate zsh)"' >> /home/node/.zshrc \
  && echo 'eval "$(mise activate bash)"' >> /home/node/.bashrc
