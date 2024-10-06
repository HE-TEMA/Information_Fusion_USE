# Flask Web Application

This repository contains a Flask web application designed for PDM-tech-05 (Information fusion). 

## How to use

### 1. Pull the Docker Image


```bash
docker pull ghcr.io/he-tema/inf_fusion:latest
```
### 2. Environment Variables

The application uses several environment variables that can be defined in the `.env` file. Here are the available variables:

- **HOST**: The host address for the application  is `127.0.0.1`.
- **PORT**: The port on which the application listens  is `5505`.
- **DEBUG**: Default is `True`.
- **BROKER_URL**: Default is `https://orion.tema.digital-enabler.eng.it`.
- **CALLBACK_URL**: URL for notifications. Default is `https://8d55-2a0c-5a84-720e-6900-729d-b76b-54d8-d2f1.ngrok-free.app/notify`.
The call back can be updated (the provided callback is for ngrok)


### 3. Run the Docker Container

After pulling the image, you can run the application using the following command:

```bash
docker run -d -p 5505:5505 --env-file .env ghcr.io/he-tema/inf_fusion:latest
```

**Explanation of the command:**
- `-d`: Runs the container in detached mode (in the background).
- `-p 5505:5505`: Maps port 5505 on your host to port 5505 on the container.
- `--env-file .env`: Passes the environment variables specified in the `.env` file.

### 3. Access the Application

Once the container is running, you can access the application by navigating to:

```
http://localhost:5505
```

### 4. Environment Variables

The application uses several environment variables that can be defined in the `.env` file. Here are the available variables:

- **PORT**: The port on which the application listens. Default is `5505`.
- **DEBUG**: Set to `True` or `False` to enable or disable debug mode. Default is `False`.
- **PROCESSING_UNIT**: Specify whether to use `cpu` or `gpu` for processing. Default is `cpu`.

### 5. Application Structure

The main components of the application include:

- `app.py`: The main Flask application file.
- `requirements.txt`: Lists the Python packages required to run the application.
- `.env`: Contains environment variable configurations for the application.

