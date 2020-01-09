**Alert: as of today, astuto is not well supported under Windows. The installation process could fail.**

Follow this steps alongside the [installation guide](https://github.com/riggraz/astuto#installation) of the README.

1. **Before doing any other thing**, type the following command in the terminal:
`git config --global core.autocrlf true`
This command configures Git to properly handle line endings (in Windows they cause problems).

2. Follow steps 1-3 of the installation guide of the README.

3. Replace the content of `docker-compose.yml` with the following:
```
version: '3'
services:
  db:
    image: postgres
    environment:
      - POSTGRES_USER
      - POSTGRES_PASSWORD
    volumes:
      - postgres-data:/var/lib/postgresql/data

  web:
    build:
      context: .
      dockerfile: ./docker/app/Dockerfile
    environment:
      - UPDATE=0
      - ENVIRONMENT
      - SECRET_KEY_BASE
      - POSTGRES_USER
      - POSTGRES_PASSWORD
      - EMAIL_CONFIRMATION
      - APP_NAME
      - SHOW_LOGO
      - POSTS_PER_PAGE
    volumes:
      - .:/astuto
    ports:
      - "3000:3000"
    depends_on:
      - db

volumes:
  postgres-data:
```

4. Follow steps 4-5 of the installation guide of the README.

If you were able to install Astuto on Windows contact us by [email](mailto:riccardo.graziosi97@gmail.com) or [Discord](https://discord.gg/SrtUMRp). If you weren't, it was probably due to the [standard_init_linux.go:211 error](https://github.com/riggraz/astuto/wiki/Common-problems#standard_init_linuxgo211-exec-user-process-caused-no-such-file-or-directory). If you encountered another problem contact us or [open an issue](https://github.com/riggraz/astuto/issues).