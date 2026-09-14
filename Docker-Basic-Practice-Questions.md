<html>
<body>
<!--StartFragment--><html><head></head><body><p>Sure. I’ve reorganized it into a <strong>clean Docker Hands-on Practice Sheet</strong> that you can use for <strong>DevOps interview preparation and practical practice</strong>.</p><h1>🐳 Docker Hands-On Practice — Questions &amp; Solutions</h1><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate → Troubleshooting<br><strong>Goal:</strong> DevOps / Docker Interview Preparation</p><hr><h2>1. Create and Run a Container</h2><p><strong>Question:</strong> Run an Ubuntu container in interactive mode.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker run -it ubuntu bash</code></pre><p><strong>Remember:</strong><br><code inline="">-i</code> → Interactive<br><code inline="">-t</code> → Terminal</p><hr><h2>2. List Running Containers</h2><p><strong>Question:</strong> Display all currently running containers.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker ps</code></pre><hr><h2>3. List All Containers</h2><p><strong>Question:</strong> Display all containers, including stopped containers.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker ps -a</code></pre><hr><h2>4. Stop a Running Container</h2><p><strong>Question:</strong> Stop a container named <code inline="">web</code>.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker stop web</code></pre><hr><h2>5. Start a Stopped Container</h2><p><strong>Question:</strong> Start the <code inline="">web</code> container.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker start web</code></pre><hr><h2>6. Restart a Container</h2><p><strong>Question:</strong> Restart the <code inline="">web</code> container.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker restart web</code></pre><hr><h2>7. Rename a Container</h2><p><strong>Question:</strong> Rename container <code inline="">web</code> to <code inline="">nginx-web</code>.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker rename web nginx-web</code></pre><hr><h2>8. Delete a Stopped Container</h2><p><strong>Question:</strong> Delete the container <code inline="">nginx-web</code>.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker rm nginx-web</code></pre><blockquote><p>The container must be stopped first.</p></blockquote><hr><h2>9. Force Delete a Running Container</h2><p><strong>Question:</strong> Delete a running container named <code inline="">web</code>.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker rm -f web</code></pre><hr><h2>10. Access a Running Container</h2><p><strong>Question:</strong> Open a shell inside a running Ubuntu container.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker exec -it &lt;container_name&gt; bash</code></pre><p>Example:</p><pre><code class="language-bash">docker exec -it web bash</code></pre><hr><h2>11. View Container Logs</h2><p><strong>Question:</strong> Display logs of the <code inline="">web</code> container.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker logs web</code></pre><hr><h2>12. Follow Live Logs</h2><p><strong>Question:</strong> View container logs continuously.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker logs -f web</code></pre><p><strong>Remember:</strong><br><code inline="">-f</code> → Follow</p><hr><h2>13. Inspect a Container</h2><p><strong>Question:</strong> Display detailed information about the <code inline="">web</code> container.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker inspect web</code></pre><p>Useful for checking:</p><ul><li><p>IP address</p></li><li><p>Mounts</p></li><li><p>Environment variables</p></li><li><p>Network</p></li><li><p>Container configuration</p></li></ul><hr><h2>14. Check Resource Usage</h2><p><strong>Question:</strong> View CPU and memory usage of running containers.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker stats</code></pre><hr><h1>⚙️ Resource Management</h1><h2>15. Limit Memory</h2><p><strong>Question:</strong> Run an Ubuntu container with a 512 MB memory limit.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker run -it --memory=512m ubuntu bash</code></pre><hr><h2>16. Limit CPU</h2><p><strong>Question:</strong> Run a container using a maximum of 1 CPU.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker run -it --cpus="1" ubuntu bash</code></pre><hr><h1>🌐 Container Deployment &amp; Networking</h1><h2>17. Run Container in Background</h2><p><strong>Question:</strong> Run an Nginx container in detached mode.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker run -d --name web nginx</code></pre><p><strong>Remember:</strong></p><p><code inline="">-d</code> → Detached/background mode</p><hr><h2>18. Port Mapping</h2><p><strong>Question:</strong> Run Nginx and expose container port <code inline="">80</code> as host port <code inline="">8080</code>.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker run -d -p 8080:80 nginx</code></pre><h3>Traffic flow:</h3><pre><code class="language-text">Browser
   |
   | :8080
   ↓
Docker Host
   |
   | :80
   ↓
Nginx Container</code></pre><p>Test:</p><pre><code class="language-bash">curl http://localhost:8080</code></pre><hr><h1>🔍 Troubleshooting</h1><h2>19. Troubleshoot a Restarting Container</h2><p><strong>Question:</strong> A container keeps restarting. What commands would you use?</p><p><strong>Solution:</strong></p><h3>Step 1 — Check container status</h3><pre><code class="language-bash">docker ps -a</code></pre><h3>Step 2 — Check logs</h3><pre><code class="language-bash">docker logs &lt;container_name&gt;</code></pre><h3>Step 3 — Inspect the container</h3><pre><code class="language-bash">docker inspect &lt;container_name&gt;</code></pre><h3>Step 4 — Check Docker events</h3><pre><code class="language-bash">docker events</code></pre><h3>Common causes:</h3><ul><li><p>Application crash</p></li><li><p>Incorrect command</p></li><li><p>Missing environment variable</p></li><li><p>Configuration issue</p></li><li><p>Permission issue</p></li><li><p>Dependency failure</p></li><li><p>Health-check failure</p></li></ul><hr><h2>20. Remove All Stopped Containers</h2><p><strong>Question:</strong> Delete all stopped containers.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker container prune</code></pre><p>⚠️ This removes <strong>all stopped containers</strong>, so use it carefully.</p><hr><h1>🖼️ Docker Images</h1><h2>21. Pull an Image</h2><p><strong>Question:</strong> Download the latest Ubuntu image.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker pull ubuntu</code></pre><hr><h2>22. List Images</h2><p><strong>Question:</strong> Display all downloaded Docker images.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker images</code></pre><p>Alternative:</p><pre><code class="language-bash">docker image ls</code></pre><hr><h2>23. Remove an Image</h2><p><strong>Question:</strong> Delete the Ubuntu image.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker rmi ubuntu</code></pre><p>If a container is still using the image, Docker may prevent removal.</p><hr><h1>📁 Copy Files</h1><h2>24. Copy File into Container</h2><p><strong>Question:</strong> Copy <code inline="">test.txt</code> from the host into <code inline="">/tmp</code> inside the <code inline="">web</code> container.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker cp test.txt web:/tmp/</code></pre><p>Verify:</p><pre><code class="language-bash">docker exec -it web ls /tmp</code></pre><hr><h2>25. Copy File from Container</h2><p><strong>Question:</strong> Copy <code inline="">/etc/hosts</code> from the <code inline="">web</code> container to the current host directory.</p><p><strong>Solution:</strong></p><pre><code class="language-bash">docker cp web:/etc/hosts .</code></pre><hr><h1>📌 Quick Interview Revision</h1>
Task | Command
-- | --
Run container | docker run
Running containers | docker ps
All containers | docker ps -a
Stop | docker stop
Start | docker start
Restart | docker restart
Delete | docker rm
Force delete | docker rm -f
Rename | docker rename
Execute command | docker exec -it
Logs | docker logs
Follow logs | docker logs -f
Inspect | docker inspect
Resource usage | docker stats
Images | docker images
Pull image | docker pull
Remove image | docker rmi
Copy files | docker cp
Remove stopped containers | docker container prune

<hr><h1>🧠 Docker Command Memory Map</h1><pre><code class="language-text">docker run       → CREATE + START
docker ps        → WHAT IS RUNNING?
docker ps -a     → WHAT EXISTS?
docker stop      → STOP
docker start     → START
docker restart   → RESTART
docker rm        → DELETE CONTAINER
docker exec      → GO INSIDE
docker logs      → WHAT HAPPENED?
docker inspect   → SHOW DETAILS
docker stats     → RESOURCE USAGE

docker pull      → DOWNLOAD IMAGE
docker images    → SHOW IMAGES
docker rmi       → DELETE IMAGE

docker cp        → COPY FILE
docker prune     → CLEAN UP</code></pre><h3>🔥 Best way to practice</h3><p>Don't just memorize the commands. Build this flow:</p><pre><code class="language-text">IMAGE
  ↓
docker pull
  ↓
CONTAINER
  ↓
docker run
  ↓
CHECK
  ↓
docker ps
  ↓
ACCESS
  ↓
docker exec
  ↓
LOGS
  ↓
docker logs
  ↓
DEBUG
  ↓
docker inspect
  ↓
STOP / DELETE
  ↓
docker stop
docker rm</code></pre><p>This gives you a much stronger foundation for the <strong>Kubernetes/EKS deployment scenarios</strong> you were practicing earlier.</p></body></html><!--EndFragment-->
</body>
</html>