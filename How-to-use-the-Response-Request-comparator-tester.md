1. Make a `nginx.conf` file equivalent to the wanted `config.json`
2. Put the `nginx.conf` file in the `test/request_responses/nginx_config` folder
3. Put the `config.json` file in the `test/request_responses/test_config` folder
4. Add the chosen test requests to the `test/request_responses/test_request` folder

IMPORTANT: 
- The `nginx.conf` file must listen to `127.0.0.1:8081`
- The `config.json` file must listen to `127.0.0.2;8080`

5. Launch `launch_request_responses_test.sh` in `test/request_responses`
6. The comparisons are shown in the terminal and in the outputs `./test_logs.txt`
7. Relaunch `launch_request_responses_test.sh` if wanted.
8. The container is automatically stopped and deleted but the image (`test.nginx`) stays and must be manually removed.