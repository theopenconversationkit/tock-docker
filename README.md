[![Gitter](https://badges.gitter.im/tockchat/Lobby.svg)](https://gitter.im/tockchat/Lobby?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=body_badge)
[![Build Status](https://app.travis-ci.com/theopenconversationkit/tock-docker.png)](https://app.travis-ci.com/theopenconversationkit/tock-docker)
[![Docker Pulls](https://img.shields.io/docker/pulls/tock/nlp_api.svg)](https://hub.docker.com/u/tock/)

# Docker images for [Tock](https://github.com/theopenconversationkit/tock)

## Run images

Several docker files are available in the [Docker Hub](https://hub.docker.com/r/tock/).

This project contains the source to build and deploy the docker files, and also provides docker-compose files for the whole Tock stack.

> [!WARNING]
> **These docker-compose files are for development and testing only. Do not use them as is in production.**
>
> They favor a quick start over security: MongoDB runs without authentication, passwords and secrets are public
> default values, and traffic is not encrypted (no TLS).
>
> Before any deployment beyond your own machine, at least:
> - enable authentication on the databases, and do not publish their ports
> - replace all the default passwords, keys and secrets, and keep them out of git
> - serve Tock over HTTPS, and remove `tock_https_env=false`
> - pin the versions of the images, and keep them up to date

### Windows users

- Windows users, you need to run dos2unix to format the mongo setup script first:

```sh
dos2unix ./scripts/setup.sh
```

### Prerequisite

Install mongosh: [https://mongodb.com/docs/mongodb-shell/](https://mongodb.com/docs/mongodb-shell/)

### Network exposure

The ports are published on `127.0.0.1` only, as these stacks are not secured (see the warning above).

To reach the services from another machine, set `BIND_ADDRESS` in the `.env` file (or in the environment):

```sh
BIND_ADDRESS=0.0.0.0
```

This applies to all the ports of the stack, including the ones of the databases (only the Traefik dashboard and some
Langfuse ports always stay on localhost): do it on a trusted network only.

On Linux, a container cannot reach the ports published on `127.0.0.1` through `host.docker.internal`. To call a
service of another stack (Langfuse for example) that way, set `BIND_ADDRESS` to the address of the Docker bridge
(usually `172.17.0.1`) for that other stack.

### Run the NLP stack: docker-compose.yml

```sh 
    #get the last docker-compose file
    curl -o docker-compose.yml https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/docker-compose.yml
    #get the script to start mongo in replicaset mode
    mkdir -p scripts && curl -o scripts/setup.sh https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/scripts/setup.sh && chmod +x scripts/setup.sh
    #get the last tag
    curl -o .env https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/.env
    #launch the stack
    docker-compose up
``` 

And go to [http://localhost](http://localhost) to use the admin interface.

The default login/password is admin@app.com/password.

### Connect to the mongo database from an IDE

In order to reach the mongo database from a client 
(if you run the bot in Intellij Idea for example), you need to add in your /etc/hosts
 (C:\windows\system32\drivers\etc\hosts for windows) these lines:
 
```sh
127.0.0.1 mongo
127.0.0.1 mongo2
127.0.0.1 mongo3
``` 

### Run the Bot API stack: docker-compose-bot.yml

```sh 
    #get the last docker-compose-bot file
    curl -o docker-compose-bot.yml https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/docker-compose-bot.yml
    #get the script to start mongo in replicaset mode
    mkdir -p scripts && curl -o scripts/setup.sh https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/scripts/setup.sh && chmod +x scripts/setup.sh
    #get the last tag
    curl -o .env https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/.env
    #launch the stack
    docker-compose -f docker-compose-bot.yml up
``` 

### Run the Bot API stack + Open WebUI: docker-compose-bot-webhook.yml

```sh 
    #get the last docker-compose-bot file
    curl -o docker-compose-bot-webhook.yml https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/docker-compose-bot-webhook.yml
    #get the script to start mongo in replicaset mode
    mkdir -p scripts && curl -o scripts/setup.sh https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/scripts/setup.sh && chmod +x scripts/setup.sh
    #get the last tag
    curl -o .env https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/.env
    #launch the stack
    docker-compose -f docker-compose-bot-webhook.yml up
``` 

- Then you have to setup:
  - a first app
  - a web connector (io/app/new_assistant/web)
  - an Open AI connector (io/app/new_assistant/openai)
  - Set the webhook to (http://demo_api_webhook:8887)
  - and add intents *greetings*, *stream*, *card*, *carousel* and *web*.

And then you can test:

- [Open WebUI](https://openwebui.com/) at http://localhost:3000 - you have to create and admin account
- A demo of [Tock React Kit](https://github.com/theopenconversationkit/tock-react-kit) at http://localhost:3001

### Use LiteLLM with the Gen AI features: docker-compose-litellm-only.yml

[LiteLLM](https://docs.litellm.ai/) exposes models of other providers (here the Ollama of the host) through an
OpenAI compatible API, to use them in Tock with the *OpenAI* provider. Run it with a RAG stack:

```sh
    mkdir -p scripts/litellm && curl -o scripts/litellm/config.yaml https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/scripts/litellm/config.yaml
    curl -o docker-compose-litellm-only.yml https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/docker-compose-litellm-only.yml
    docker compose -f docker-compose-rag-pgvector.yml -f docker-compose-litellm-only.yml up -d
```

The models are listed in `scripts/litellm/config.yaml` (by default `qwen2.5-16k` and `mxbai-embed-large`, as in the
[RAG tutorial](https://doc.tock.ai/tock/master/getting-started/rag-tutorial.html)). In the Gen AI settings of
Tock Studio, choose the *OpenAI* provider with:

- Api key: `sk-tock-litellm` (or the value of `LITELLM_MASTER_KEY`)
- Base url: `http://litellm:4000/v1`
- Model name: the `model_name` of the model in `scripts/litellm/config.yaml`

For an embedding model that is not an OpenAI model, check the *Check embedding context length* option (Tock 26.9.3 and later)
(`check_embedding_ctx_length` in the indexing tool configuration):

- with a LiteLLM model of the `ollama/` provider, as in the default configuration, LiteLLM turns the tokens sent by
  Tock back into texts: the option can stay activated;
- with a model of the `openai/`, `azure/` or `hosted_vllm/` provider (an OpenAI compatible server such as vLLM or TEI),
  LiteLLM forwards the tokens of the OpenAI tokenizer as is: deactivate the option, otherwise the model receives tokens
  it cannot read (errors, or a poor similarity search).

### Run the Open Data Bot example: docker-compose-bot-open-data.yml

This docker-compose file starts the NLP stack with the [Open Data Bot](https://github.com/theopenconversationkit/tock-bot-open-data).

 

* Edit the file [bot-open-data-variables.env](https://github.com/theopenconversationkit/tock-docker/blob/master/bot-open-data-variables.env) and set the required env variables.
 
You will need a (free) [SNCF Open Data key](https://data.sncf.com/) and
 
   * optionally a Messenger application with "messages" and "messaging_postbacks" webhook events activated - look at the [Facebook documentation](https://developers.facebook.com/docs/messenger-platform/guides/quick-start) 
   and [Tock Messenger Configuration](https://github.com/theopenconversationkit/tock/tree/master/bot/connector-messenger) instructions. 

   * optionally a Google Assistant project (see https://developers.google.com/actions/sdk/create-a-project ) - sample project file here: [google_actions_fr.json](https://raw.githubusercontent.com/theopenconversationkit/tock-bot-open-data/master/src/main/resources/google_actions_fr.json)
   Look at [Tock Google Assistant configuration](https://github.com/theopenconversationkit/tock/tree/master/bot/connector-ga).
 

```sh 
    #get the file
    curl -o bot-open-data-variables.env https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/bot-open-data-variables.env
``` 

Then edit the values:


```sh 
    #Sncf open data api user
    tock_bot_open_data_sncf_api_user=
``` 

* Also to test the bot with Messenger or Google Assistant, a secure ssl tunnel (for example [ngrok](https://ngrok.com/)) is required:

```sh 
    ngrok http 8080
``` 

* Then run the bot

```sh 
    #get the last docker compose file
    curl -o docker-compose-bot-open-data.yml https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/docker-compose-bot-open-data.yml
    #get the script to start mongo in replicaset mode
    mkdir -p scripts && curl -o scripts/setup.sh https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/scripts/setup.sh && chmod +x scripts/setup.sh
    #get the last tag
    curl -o .env https://raw.githubusercontent.com/theopenconversationkit/tock-docker/master/.env
    #launch the stack
    docker-compose -f docker-compose-bot-open-data.yml up
``` 

* Take the ngrok value (ie  https://xxxx.ngrok.io ) and use it 
   * In the webhook interface of Messenger settings, to specify :
        * the url : https://xxxx.ngrok.io/messenger
        * the verify token you set in tock_bot_open_data_webhook_verify_token env var
   * In the Google Assistant project file      

Now you can start to talk to the bot!

## Build images

You will need [Maven](https://maven.apache.org/) and [Git](https://git-scm.com/).

```sh 
    git clone https://github.com/theopenconversationkit/tock-docker.git
    cd tock-docker
    mvn package docker:build
```    

### Build images under corporate proxy

The docker build is based on buildx so build occurs on a buildx builder node, this node run as a docker container that unfortunatly doesn't inherit proxy environment variables.

To set your corporate proxy environment variable and use your coporate proxy during docker build stage you will need to define a custom docker buildx builder like this :
```sh
docker buildx create\
   --driver-opt env.http_proxy="http://yourcoporateproxy:3128"\
   --driver-opt env.https_proxy="http://yourcoporateproxy:3128"\
   --name builder_with_corporate_proxy
```

*Note that the builder name builder_with_corporate_proxy can be customized.*

Then define this environment variable :
```sh
BUILDX_BUILDER=builder_with_corporate_proxy mvn package docker:build
```

If needed you can remove / delete this builder using : `docker buildx rm builder_with_corporate_proxy`

## Apple Silicon (M1/M2/...)

### set PLATFORM env var

```sh 
PLATFORM=arm64v8/ docker compose up
```

### Run Mongo

```sh 
./etc/startMongoOnARM    
```

## Troubleshooting

### RAG - My Open Search cluster / dashboard isn't working

Open Search needs severeal configuration to work :
*  See Important host settings : https://opensearch.org/docs/latest/install-and-configure/install-opensearch/docker#important-host-settings
*  Open Search needs a lot of free space on your disk when it starts you may have this lines in nodes logs `high disk watermark [90%] exceeded` if so increase your free storage by at least 10 Gb
