# tentacle
## Install Ceph 
apt install -y cephadm

CEPH_RELEASE=20.2.0
curl --silent --remote-name --location https://download.ceph.com/rpm-${CEPH_RELEASE}/el9/noarch/cephadm
chmod +x cephadm
mv cephadm /usr/local/bin/

cephadm install podman


## Bootstrap eph
sudo cephadm bootstrap --mon-ip 172.71.1.180 --cluster-network 172.71.2.0/24 --initial-dashboard-user admin --initial-dashboard-password admin


## Install Ceph Commnon
cephadm shell

cephadm add-repo --release squid
cephadm install ceph-common
apt install ceph-common


## Add Host
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-osd01
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-osd02
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-osd03
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-rgw01
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-rgw02
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-ha01
ssh-copy-id -f -i /etc/ceph/ceph.pub lab-nice-ha02



## ceph orch host label add lab-nice-osd03 osd,mon

ceph orch host add lab-nice-osd01 172.71.1.181 osd mon
ceph orch host add lab-nice-osd02 172.71.1.182 osd mon
ceph orch host add lab-nice-osd03 172.71.1.183 osd mon 
ceph orch host add lab-nice-rgw01 172.71.1.184 rgw
ceph orch host add lab-nice-rgw02 172.71.1.185 rgw
ceph orch host add lab-nice-ha01 172.71.1.186 lb
ceph orch host add lab-nice-ha02 172.71.1.187 lb 




## Add Disk
ceph orch device ls
ceph orch daemon add osd lab-nice-osd01:/dev/sdb
ceph orch daemon add osd lab-nice-osd02:/dev/sdb
ceph orch daemon add osd lab-nice-osd03:/dev/sdb


## Replace mon to label mon
ceph orch apply mon --placement="label:mon"
ceph config set mon mon_allow_pool_delete true






## Setup RGW Service
# enable module rgw
ceph mgr module enable rgw

# Create Realm
radosgw-admin realm create --rgw-realm=myrealm --default
radosgw-admin zonegroup create --rgw-zonegroup=region-a --master --default
radosgw-admin zone create --rgw-zonegroup=region-a --rgw-zone=zone-dc --master --default

radosgw-admin period update --commit








# Advanced Config
ceph config rm client.rgw.kamui  rgw_rados_tracing 
ceph config rm client.rgw.kamui  rgw_op_tracing 
ceph config rm client.rgw.kamui  rgw_enable_ops_log
ceph config rm client.rgw.kamui  rgw_enable_usage_log
ceph config rm client.rgw.kamui  rgw_ops_log_rados
ceph config rm client.rgw.kamui  rgw_user_counters_cache
ceph config rm client.rgw.kamui  rgw_bucket_counters_cache


ceph config set client.rgw.kamui rgw_rados_tracing true  // fail
ceph config set client.rgw.kamui rgw_op_tracing true     // fail
ceph config set client.rgw.kamui rgw_enable_ops_log true  
ceph config set client.rgw.kamui rgw_enable_usage_log true
ceph config set client.rgw.kamui rgw_ops_log_rados true	
ceph config set client.rgw.kamui rgw_user_counters_cache true
ceph config set client.rgw.kamui rgw_bucket_counters_cache true
ceph config set mgr mgr/prometheus/exclude_perf_counters true




######### Enable monitor
ceph config set client.rgw.kamui rgw_frontends "beast port=80 status_port=9090"
ceph config set client.rgw.kamui rgw_enable_ops_log true  
ceph config set client.rgw.kamui rgw_enable_usage_log true
ceph config set client.rgw.kamui rgw_ops_log_rados true	
ceph config set client.rgw.kamui rgw_user_counters_cache true
ceph config set client.rgw.kamui rgw_bucket_counters_cache true
ceph config set mgr mgr/prometheus/exclude_perf_counters true

ceph orch restart rgw.kamui









## virtual host stype
ceph config set client.rgw.kamui rgw_resolve_cname true
ceph config set client.rgw.kamui rgw_dns_name s3.kamui.ceph.local




# gen ssl
openssl genrsa -out localCA.key 2048
openssl req -x509 -new -nodes -key localCA.key -sha256 -days 3650 -out localCA.pem -subj "/C=TH/ST=Bangkok/L=Bangkok/O=MyLab/CN=Local Root CA"

touch s3-wildcard.ext
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = s3.kamui.ceph.local
DNS.2 = *.s3.kamui.ceph.local
# เผื่อสำหรับ Tenant ถ้าคุณยังใช้โครงสร้างเดิม
DNS.3 = *.*.s3.kamui.ceph.local


# 1. สร้าง Private Key ของตัว Certificate
openssl genrsa -out s3-wildcard.key 2048

# 2. สร้าง CSR (Certificate Signing Request)
openssl req -new -key s3-wildcard.key -out s3-wildcard.csr \
-subj "/C=TH/ST=Bangkok/L=Bangkok/O=MyLab/CN=*.s3.kamui.ceph.local"

# 3. เซ็นชื่อใบเซอร์ด้วย Root CA ที่เราสร้างไว้ในข้อ 1
openssl x509 -req -in s3-wildcard.csr -CA localCA.pem -CAkey localCA.key \
-CAcreateserial -out s3-wildcard.crt -days 365 -sha256 -extfile s3-wildcard.ext


cat s3-wildcard.crt s3-wildcard.key > s3-wildcard.combined.pem


sudo cp localCA.pem /usr/local/share/ca-certificates/localCA.crt
sudo update-ca-certificates

curl -vI https://kkk.s3.kamui.ceph.local


