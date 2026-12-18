
1. As the developer user, deploy the virtual-rtsp application to the new non-http-review-rtsp project, and
verify that the virtual-rtsp pod is running.
The application consists of the ~/DO280/labs/non-http-review/virtual-rtsp.yaml file.
2. Expose the virtual-rtsp deployment by using the LoadBalancer service.
Access the virtual-rtsp application by using the URL in the media player. Run the vlc rtsp://EXTERNALIP:8554/stream command to play the stream in the media player.
3. Create a udn-nginx namespace with a primary UDN that uses the 10.42.0.0/24 IP address range. Add the
developer user as an administrator to the udn-nginx project.
4. As the developer user, deploy the nginx application to the udn-nginx project, and verify that the nginx pod is
running. The application consists of the ~/DO280/labs/non-http-review/nginx.yaml file.
5. Scale the nginx deployment to two replicas. Verify that the two pods are on the same UDN and that they can
communicate with each other by using the curl command. The nginx application is configured to listen on port
8080
