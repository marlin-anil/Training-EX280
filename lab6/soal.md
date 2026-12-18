
1. As the developer user, deploy the virtual-rtsp application to the new non-http-review-rtsp project, and
verify that the virtual-rtsp pod is running. The application consists of the ~/DO280/labs/non-http-review/virtual-rtsp.yaml file.

code:
oc login -u developer -p developer 
oc new-project non-http-review-rtsp
cd ~/DO280/labs/non-http-review/
oc apply -f virtual-rtsp.yaml
oc get deployment
oc get pod

# troubleshoot pod pending case insuffient memory
oc set resource deployment/namapod --request=memory=64mi --limits=memory=128mi 
atau
oc set resource deployment/namapod --request=cpu=100m,memory=64mi --limits=cpu=150m,memory=128mi 

3. Expose the virtual-rtsp deployment by using the LoadBalancer service.
Access the virtual-rtsp application by using the URL in the media player. Run the vlc rtsp://EXTERNALIP:8554/stream command to play the stream in the media player.

code:
oc expose deployment/namadeployment --name namaservice --type LoadBalancer --port 8854

5. Create a udn-nginx namespace with a primary UDN that uses the 10.42.0.0/24 IP address range. Add the
developer user as an administrator to the udn-nginx project.

code:
#karna ini primary udn jadi perlu dikasih label udnprimary ini default dari kubernetes bisa di check juga di log ui nya login as administrator
oc apply -f namespace.yaml
masuk ke field Networking dilanjutkan pilih UserDefinedNetwork untuk UDN ini menggunakan nama project yang di deploy oleh namespace.yaml
input range ip, lanjut create

validasi di cli : oc get userdefinednetworks.k8s.ovn.org
add role:
oc adm policy add-role-to-user admin developer -n udn-nginx

7. As the developer user, deploy the nginx application to the udn-nginx project, and verify that the nginx pod is
running. The application consists of the ~/DO280/labs/non-http-review/nginx.yaml file.

code:
oc login -u developer -p developer
oc project udn-nginx
untuk mempersingkat waktu permintaan scale aku langsung ubah di file deployment nginx.yaml
replicas: 2
oc apply -f nginx.yam
oc get pods

9. Scale the nginx deployment to two replicas. Verify that the two pods are on the same UDN and that they can
communicate with each other by using the curl command. The nginx application is configured to listen on port
8080

code:
cara test komunikasi antar pod menggunakan command curl 
check dulu ip dari udn, pastikan ip sesuai dengan range ip yang di define saat membuat udn
oc get pod namapod1 -o yaml | grep -A10 interface 
      },{
          "name": "ovn-kubernetes",
          "interface": "ovn-udn1",
          "ips": [
              "10.42.0.13"
oc get pod namapod2 -o yaml | grep -A10 interface 
          "name": "ovn-kubernetes",
          "interface": "ovn-udn1",
          "ips": [
              "10.42.0.14"
              
oc exec pod namapod1 --curl http://10.42.0.14:8080

