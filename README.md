# Main Gate ALPR

# How does it work?

This is just a high-level explanation, if you want a more in-depth understanding, read the [env config](#how-to-configure-env) + source code :D

1. When you start the web server, all env variables and ai models all loaded into memory.
2. If you enabled result saving, the directory for results will get created
3. Two threads get spin up,
   - First one reads frames from the IP cam / video and ensures to always be connected to the input source. If you're running in DEBUG, you'll see a window from the camera.
4. The second one gets the latest frame and passes it to pure yolo.
5. After analyzing, the program crops all cars into an array and checks whether you're not far enough
6. After that, it passes the cropped image to fine-tuned yolo for license plates.
7. The license plate gets cropped and pre-processed (more inside `./utils.py`)
8. Then the license plate gets separated into each character which gets passed to tesseract while using all possible threads
9. License plate value gets finalized and validated ([more on the validation](#how-to-configure-env))
10. License plate and cropped car gets sent to all websocket-connected clients.
    - and optionally saved into DB/Results dir, based on your .env

# How to setup

## Prerequisites

- install miniconda3 env manager and terminal
- python 3.11.2
- docker (optional, in case you need db for local dev)
- rust (optional, in case you want to try out the example provided client, however you can connect to the websocket server through any other app, like Postman)

1. Go into `./ai/resources` folder
2. ```
   cat yolov8m_* > yolov8m.pt
   cat yolov8l_* > yolov8l.pt
   cat yolov8x_* > yolov8x.pt
   cat andrewmvd_dataset_* > andrewmvd_dataset.zip
   cat aslanahmedov_dataset_* > aslanahmedov_dataset.zip
   cat tdiblik_lp_finetuned_yolov8m_* > tdiblik_lp_finetuned_yolov8m.pt
   cat tdiblik_lp_finetuned_yolov8l_* > tdiblik_lp_finetuned_yolov8l.pt
   cat tdiblik_lp_finetuned_yolov8x_* > tdiblik_lp_finetuned_yolov8x.pt
   cp yolov8*.pt ..
   ```
3. Go back into root folder
4. `pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118`
   - or equivalent, [based on your system configuration](https://pytorch.org/#:~:text=Aid%20to%20Ukraine.-,INSTALL%20PYTORCH,-Select%20your%20preferences)
5. Install [tesseract](https://tesseract-ocr.github.io/tessdoc/Installation.html)
6. `pip install -r requirements.txt`
7. Make sure you're doing this with the same (unix) user the program is gonna be run with! In case you're doing this under another user, make sure to complete steps 4-6 with `sudo -H -u <usr> pip3 install ...` prefix.

## Start the websocket and matching server

1. Go into `./server`
2. Copy `.env.development` to `.env`
3. [Setup env](#how-to-configure-env)
4. Setup db server (optional, depends on your `.env`)
   1. Make sure you're following Microsoft's licensing requirements since the DB I chose is MSSQL. I did this because it's already integrated at my workplace. Personally, I use 0.0 Go into ./server
0.5 Copy .env.development to .env

# creating the docker container 
1. docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=MyV€ryStr0ngP4ssW0rĐ" \
 -p 1433:1433 --name main_gate_aplr_db --hostname main_gate_aplr_db \
 -v "$(pwd -W)/db/data:/var/opt/mssql/data" \
 -v "$(pwd -W)/db/log:/var/opt/mssql/log" \
 -v "$(pwd -W)/db/secrets:/var/opt/mssql/secrets" \
 -d mcr.microsoft.com/mssql/server:2022-latest

2. winpty docker exec -it main_gate_aplr_db "bash"
3. export QUERY_TO_EXECUTE="if not exists(select * from sys.databases where name = 'lpdb') begin create database lpdb end
go
use lpdb

if not exists(select 1 from sys.tables where name = 'main_gate_alpr_license_plates' and type = 'U') begin
    create table main_gate_alpr_license_plates (
        -- filled out by the server
        id uniqueidentifier primary key,
        license_plate nvarchar(10) not null,
        captured_at datetime not null,

        -- filled out by the user
        license_plate_corrected nvarchar(10),
        visitor_name nvarchar(50),
        visitor_company_name nvarchar(50),
        visitor_receiver_name nvarchar(50),
        visit_reason nvarchar(200),
        soft_deleted bit not null default 0,
        drove_away_at datetime,
    ) 
end
go"


4. /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "MyV€ryStr0ngP4ssW0rĐ" -Q "$QUERY_TO_EXECUTE"

5. Automate the startup process (optional, recommended)
   - Create a file named `main-gate-alpr-server.service` inside `/etc/systemd/system`
   - Copy contents of the `./server/main-gate-alpr-server.example.service` into `main-gate-alpr-server.service` and make sure to fill in the `<<usr>>` in the process.
   - `sudo systemctl daemon-reload`
   - `sudo systemctl enable main-gate-alpr-server.service`
   - `sudo systemctl restart main-gate-alpr-server.service`
   - `sudo systemctl status main-gate-alpr-server.service` (optional, make sure the process is running)
   - `sudo journalctl -u main-gate-alpr-server.service` (optional, see logs)
6. `python server.py`


## miniconda3 env
1. go into /server
2. After succesfully runninng the docker container
3. `activate yolo_alpr`
4. python server.py then would result in successful run of the server, with all the dependencies satified.
## Start the example client (optional)

1. Go into `./client`
2. Make sure variable `WEBSOCKET_URL` is set up correctly inside `./client/src/main.rs` based on your server's `.env` (sorry, I was too lazy to implement env config only because of this one variable)
3. Run `cargo r`
4. You should see one of the following states
   - Client can be trying to connect
     - ![reconnecting picture](./readme/client_reconnecting.png)
   - Client can be disconnected (hover over for more info)
     - ![connection closed picture](./readme/client_connection_closed.png)
   - Or working as intended! (if you setup everything correctlly)
     - ![connected and working](./readme/client_connected_working.png)

## Train your own model (optional)

1. Go into `./ai` folder
2. `export PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:512` (on Linux) or `set PYTORCH_CUDA_ALLOC_CONF=max_split_size_mb:512` (on Windows)
3. `python prepare.py`
4. Go into `train.py` and configure which pre-trained model you want to use.
5. `python train.py`
   - If you encounter an error with the path, running the program again will probably solve it. For some reason (ultralytics related ¯\_(ツ)\_/¯) it sometimes fails on the first launch in a new directory. If your error persists, open a new issue.
   - If you run out of GPU memory, or encounter any error while training, play around with the `batch` variable. On my RTX 3070 Ti, 16 batches for smaller models (n/s/m) is enough, however for larger models (l/x), I had put the batches down to 8

## Test your/provided models visually (optional)

1. Go into `./ai` folder
2. Run the following command: `python test.py {path_to_your_or_provided_model} {path_to_image_to_test_on}`
3. You can now visually check your AI model's output (you should probably use your own image for testing)

## How to configure env

You can find an example config at `./server/.env.development`

### Base (change behavior in a noticable way)

- DEBUG
  - If you want to see debug information, set the value to `True`.
  - This will not only show logs, open a window where you can see the video feed, but also save intermediate files while matching, so you can inspect them, into `./server/intermediate_detection_files`
  - If you want to disable this, just remove the option or set it to any other value than `True`
- WS_PORT
  - **required**
  - Determines the port of the web socket server.
- RTSP_CAPTURE_CONFIG
  - **required**
  - Video input for matching.
  - This can be either a custom video, in that case, specify the file path (eg. `"./test.mp4"`), or RTSP path (eq. `"rtsp://{username}:{password}@{ip}:{port_probably_554}/Streaming/channels/1/"`). You can probably find RTSP config info at the following path of your IP cam (`http://{ip}:{port_probably_80}/Streaming/channels/1/`). If you're unable to find the config, try changing around the channels part of the url (eq. `1/2/3,...`).
  - If you're not sure whether you've configured this variable correctly, go into `./server` and run `python test_rtsp.py`. It will use your `.env`, just as the web server would, and provide you with visual feedback.
- PURE_YOLO_MODEL_PATH
  - **required**
  - Pure unedited yolo(v8) model is used for car recognition.
  - As long as it's yolov8, it does not matter, which type (n/s/m/l/x) you choose. To save you some time, you can find the models at `./ai/resources/yolov8*.pt`.
  - Example value could like `"../ai/resources/yolov8n.pt"`
- LICENSE_PLATE_YOLO_MODEL_PATH
  - **required**
  - Fine-tuned model path used for matching license plates.
  - I have fine-tuned every single version of Yolo already, so you don't have to. You can find it under `tdiblik_lp_finetuned_yolov8*.pt` (where `*` represents the model type)
- DB_ENABLED
  - If you want to insert results into the database, set this value to `True`.
  - If you set this value to `True`, make sure to follow the db-setup guide.
  - You can find the db schema at `./db/init.sql`. Only `id`, `license_plate`, and `captured_at` fields are required for the web socket server to work, however since this server is used as a part of a proprietary solution, I just included the whole schema as is in the proprietary solution :D. Feel free to edit it to fit your use case.
  - if you want to disable this, just remove the option or set it to any other value than `True`
  - If you enable DB, all of the following env options are considered as **required**
  - DB_SERVER
    - Sql server IP / DNS alias (eg. `localhost`)
  - DB_PORT
    - You probably want to set the value to `1433` since that is the default MSSQL port.
  - DB_NAME
    - Name of the database to use inside your database server
    - If you used the `./db/init.sql`, you want to set this value to `lpdb`
  - DB_USER
    - Database user to use
    - If you used the docker setup command, or didn't change defaults (not recommended), you want to set this value to `SA`
  - DB_PASSWORD
    - Password of the database user
    - If you used the docker setup command, you want to set this value to `MyV€ryStr0ngP4ssW0rĐ`
- SAVE_RESULTS_ENABLED
  - If you want to save car and license plate images matched, set this value to `True`.
  - If you want to disable this, just remove the option or set it to any other value than `True`
  - If you enable saving results, all of the following env options are considered as **required**
  - RESULTS_PATH
    - Path where to save results (will be created if not exists)
    - Eg. `"./results"`
- SHOULD_SEND_SAME_RESULTS
  - Once a license plate is matched, there's a check on whether to send the result. Basically, if the program already sent the license plate value, same as the one currently matched, in the last 5 minutes, the license plate matched will get ignored.
  - If you want to enable this behavior (default), just remove the option or set it to any other value than `True`
  - If you want to disable this behavior and process all matches, set this value to `True`.

