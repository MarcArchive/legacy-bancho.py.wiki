# Installing b.py on a local enviroment

- Bind mysql-server and redis-server on following **Docker** adress
``172.18.0.1`` **AND**
``127.0.0.0 as primary (that should be the default)``

- Build the application
`make build`

- Copy the `.env.example` to `.env` and change creds
- Do not touch the hosts

- Run the application
`bash run_server.sh`