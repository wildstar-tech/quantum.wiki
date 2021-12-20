Sharepoint Directory: [Link](https://wildstartech.sharepoint.com/sites/MissionOperations/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FMissionOperations%2FShared%20Documents%2FGeneral%2FMission%20Systems%2FAWS%20Cloud%2F04%20%2D%20mongo%2Dserver&viewid=486600ef%2Dcdce%2D4851%2D95aa%2D57019246a19f)

### (1) Install MongoDB

Link: https://docs.mongodb.com/v4.4/tutorial/install-mongodb-on-amazon/

Create file `/etc/yum.repos.d/mongodb-org-4.4.repo`, and paste following contents

```bash
[mongodb-org-4.4]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/amazon/2/mongodb-org/4.4/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.4.asc
```

...and then run:

```bash
> sudo yum install -y mongodb-org
```

### (2) Configuration Change

Within `/etc/mongod.conf`, make these three change:

1. Edit `net.bindIp` setting to `0.0.0.0`
2. Add `security.authorization` setting and set to `enabled`
3. Edit `storage.dbPath` setting to `/data/mongo`

### (3) Volume Mounts

https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html

```bash
# creating filesystem on volume
fs_type=$(sudo file -s /dev/xvdf)
if [[ "$fs_type" == *"SGI XFS"* ]]; then
    echo "Filesystem already created. Does NOT require any more actions to create filesystem. Doing so will overwrite existing data."
else
    echo "Filesystem not found on /dev/xvdf. Creating now..."
    sudo mkfs -t xfs /dev/xvdf
fi

# mounting volume
[ -d "/data" ] || sudo mkdir /data
if [[ $(lsblk | grep -q xvdf) ]]; then
    echo "Device /dev/xvdf already mounted."
else
    echo "Mounting device /dev/xvdf to mountpoint: /data"
    sudo mount /dev/xvdf /data
fi
[ -d "/data/mongo" ] || sudo mkdir /data/mongo && sudo chown -R mongod:mongod /data/mongo

# setting up auto mount
lsblk -o +UUID
# grab the UUID for /data from ^^ above command

sudo cp /etc/fstab /etc/fstab.orig
sudo echo "UUID=<insert UUID here>     /data       xfs    defaults,nofail   0   2" >> /etc/fstab
```


### (4) Start MongoDB

```bash
# to start
> sudo systemctl start mongod

# to check status
> sudo systemctl status mongod
```

### (5) User setup

Start Mongo shell

```bash
> mongo
```

Create Admin user

```bash
# User: admin
# Pass: Y&*UW!LLt8nFDtXe

> use admin
> db.createUser(
  {
    user: "admin",
    pwd: "Y&*UW!LLt8nFDtXe",
    roles: [ { role: "root", db: "admin" } ]
  }
)
```

**Credentials**
Stored in AWS Secrets Manager under `app/quantum` name

