### Step 1:
Download docker desktop

### Step 2:
Make a folder for your project, for example `Dockerzero`

### Step 3:
create e file called `Dockerfile` (without an extension) in that folder that contains the following

    # Selecting the latest debian build
    FROM debian:latest

    # installing necessary programs and cloning the repo
    RUN apt update
    RUN apt install git-all
    RUN apt install wget
    RUN git clone --recursive https://github.com/Eng1n33r/flipperzero-firmware.git
    RUN mv flipperzero-firmware /home
    RUN /home/flipperzero-firmware/fbt 
