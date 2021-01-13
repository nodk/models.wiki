Welcome to the models wiki!
```
version: "2.4"
services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        BASE_IMAGE: tensorflow/tensorflow:2.2.0-gpu-jupyter
    runtime: nvidia
    image: nodk/delf
    volumes:
      - "../models:/app/models"
```
