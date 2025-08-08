### Intro
Everything that can run in a Docker container can also run on Andasy if you simply understand the configuration files and required environment variables.

We are going to look at how you can deploy a MongoDB Docker Image on Andasy and connect to your backend application.

> For now, Andasy exposes HTTP/HTTPS ports ONLY to the public. For things that work over TCP or UDP, you can only connect to them via organization's Virtual Private Network.

### Steps
1. Create a directory for your Project
```bash
mkdir andasy-mongo && cd andasy-mongo
```


2. Add this in `Dockerfile`
```dockerfile
FROM mongo:latest

COPY ./mongod.conf /etc/mongo/mongod.conf

CMD ["--config", "/etc/mongo/mongod.conf"]
```


3. Add this in `mongodb.conf`
```yaml
processManagement:
  fork: false

net:
  bindIpAll: true
  port: 27017 # The port number for mongod to listen on.
  ipv6: true

storage:
  dbPath: /data/db # The directory where MongoDB stores its data files.

```


4. Create an app name if you haven't done so
```bash
andasy setup
```
When asked to overwrite `Dockerfile` responds with No.
> **_Make sure you select the same organization your backend app is deployed to!_**


5. Create a persistence volumes for your MongoDB data

To persist the machine's data on Andasy you must create a persistent volume for it. For more info, see [Volumes on Andasy](https://docs.andasy.io/docs/services/volumes)
```bash
andasy volumes create <volume-name>
```
Replace `<volume-name>` with your desired volume name


6. Inside the generated `andasy.hcl` add the following `app.storage` section
```hcl
app_name = "mongo"

app {

  env = {}
  ...
  ...
  ...

  storage {
    name = "<volume-name>"
    destination = "/data/db"
  }
}
```
Replace `<volume-name>` with the name of the volume create on step 5


7. Add MongoDB root password and username environment variables in your secrets
```bash
andasy secrets set MONGO_INITDB_ROOT_USERNAME="root" MONGO_INITDB_ROOT_PASSWORD="your-password"
```
> **_Remember to change your password to be something very strong._**

8. Deploy on Andasy
```bash
andasy deploy
```
> You can not visit your app in Browser since MongoDB does not listen on HTTP server


### Connecting to Database
All apps in the same organization share the same Virtual Private Network that connect them together. `app-a` can reach to `app-b` using `app-b.internal`.

For the case of our MongoDB, let's say we called our app `mongo-app`; then the connect URL would be `mongodb://[username:password@]mongo-app.internal:27017/`