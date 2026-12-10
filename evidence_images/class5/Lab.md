## Risk analysis
- user: 0 - the app runs as root so if hacker expoits the app, he can get root inside the container
- priviledge: true - This gives the container all the access to host devices
- DB_PASSWORD / MYSQL_ROOT_PASSWORD - The secret is hardcoded
- ports are binded to 0.0.0.0 so the app is reachable from every network interfaces
- We should add "no-new-privileges" to keep attackers from escalating privileges
- Should add "depends_on" to make sure that the app is not starting before the DB
- No DB health check
- image tag should specify the digest to avoid hacker pointing the tag to different container

## Correct version of the compose file
- See compose.yaml

## Fix
- Remove 'privilege'
- Add 'no-new-privileges=true'
- Add .env file to store credentials
- Instead of exposing the web on '0.0.0.0', publish it on '127.0.0.1'
- Add DB healthcheck and depends_on

## Scan finding
- SYNTHETIC-1: Infra team should be responsible to upgrade the HTTP parser to the patched version then rebuild and redeploy it. Also, the patched version is already available so the fix is easy and fast

- SYNTHETIC-2: The problem was found in the build stage so I guess if it is in the runtime image the we remove the image or upgrade it. The platform teal should be the one incharge of this

- SYNTHETIC-3: The owner must check wether the app is using it. If not then remove the dependency, else, add a mitigation and check again when the patch is released.
