# Your First Container

Hands-on lab covering docker run, the container lifecycle, port mapping, logs, and exec.

## Commands Covered

```bash
docker run alpine echo "Hello, container!"
docker run -d --name web -p 8080:80 nginx
docker logs -f --tail 20 web
docker exec -it web bash
docker stop web
docker start web
docker restart web
docker rm web
```
