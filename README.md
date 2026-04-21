# owu-isolated

## what is this?

This is a simple pattern to allow for stronger isolation of a local [Open WebUI](https://openwebui.com/) system by restricting external traffic except via proxy servers, which only allow access from clients to open-webui and open-webui to the LLM server.

Additionally, the OFFLINE_MODE and HF_HUB_OFFLINE environment variables are set by default to discourage open-webui from trying to connect to the Internet.

The LLM server portion is hosted separately as MacOS does not currently allow virtualizing GPUs. This was set up on MacOS, running Docker containers on [Colima](https://github.com/abiosoft/colima).

For added isolation, one could also restrict the client and local LLM server. On MacOS, a tool like [Little Snitch](https://www.obdev.at/products/littlesnitch/index.html) should work.

## how to use it?

`docker compose up` will pull two publicly available container images for open-webui and nginx and then start everything up. open-webui (via the nginx proxy) will then be available on **port 3000**.


## traffic flow:

```
client -> external-to-app-proxy -> open-webui -> app-to-llm-proxy -> local LLM server
```

## proxies

The proxy servers are multiple configurations in a single nginx container.

### external -> app

The external-to-app-proxy config is mostly following the pattern set out in https://docs.openwebui.com/reference/https/nginx, but far simplified because there is no HTTPS support included.

### app -> LLM server

The app-to-llm-proxy config is set up as a simple stream without any understanding of http, even though the LLM servers are generally http.


For LM Studio:
```
stream {
    server {
        listen 1234;
        proxy_pass host.docker.internal:1234;
    }
```

For other servers like llama.cpp, enter the port being used.
```
stream {
    server {
        listen 8033;
        proxy_pass host.docker.internal:8033;
    }
}
```

llama.cpp would then have a command like `llama-server --host 127.0.0.1 --port 8033`.

Then, in open-webui, in the Admin Panel -> Settings -> Connections use a host like `http://nginx-proxy:8033/v1` where `nginx-proxy` matches the name of the service in the docker-compose.yml file and the port matches the port used above.