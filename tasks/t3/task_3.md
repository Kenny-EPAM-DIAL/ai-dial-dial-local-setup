# Test Echo application with local run

1. Open console for `/tasks/t3/` and **destroy** compose that we run in **t2** task:
    ```bash
    docker compose down -v --remove-orphans
    ```
> As you can see we have [echo app](echo/app.py) and don't have its Dockerfile here – we will work from now with `docker-compose.yml` in the project root.

> It is hard to develop and debug an application if it always runs inside a Docker container (rebuild time, debugging complexity).

> From now on we will run the application from IDE / console on the host and configure Core so that it can talk to this locally running application.

2. Open `/core/config.json` (in project root) and add configs for Echo app:
   - Into `applications`:
     ```json
     "echo": {
       "displayName": "My Echo App",
       "description": "Simple application that repeats user's message",
       "endpoint": "http://host.docker.internal:5022/openai/deployments/echo/chat/completions"
     }
     ```
> `host.docker.internal` is a special hostname that allows containers to reach your host machine where the Echo app will run on port `5022`.

3. From the project root, run docker-compose:
    ```bash
    docker compose up -d
    ```
4. Check that services are up:
    ```bash
    docker compose ps -a
    ```

5. Create virtual environment for the Echo app (optional, but recommended) and install dependencies:
    ```bash
    cd ./tasks/t3/echo/
    pip install -r requirements.txt
    ```

6. Run Echo application locally (from IDE or console):
    ```bash
    python app.py
    ```
> The app will start HTTP server on `0.0.0.0:5022` so Core can reach it through `host.docker.internal:5022`.

7. Open in browser [local DIAL Chat](http://localhost:3000/marketplace) and check that it works.
   - Select **My Echo App** in marketplace and send any message in chat – you should get the same message back.
   <img src="_screenshots/test.png">
   <img src="_screenshots/log.png">

8. Open the [echo app](echo/app.py) and replace:
    ```python
    choice.append_content(last_user_message.content or "")
    ```
   with:
    ```python
    choice.append_content(f"abracadabra\n{last_user_message.content}" or "Oops...")
    ```

9. Restart **Echo application** (stop and run `python app.py` again), **DO NOT** restart docker-compose!
10. Open in browser [local DIAL Chat](http://localhost:3000/marketplace) and test Echo app again, check that `abracadabra` is present before your original text:
   <img src="_screenshots/upd_chat.png">

## The main goal of this task:

> The main goal is to show that you can configure an application in Core config and run it in IDE, getting the latest changes with just one reload of the app process.

> With such config you don't need to rebuild the app container for every change, and it is easy to debug. You can add as many apps as you want into one Core config.
