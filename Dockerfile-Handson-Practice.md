<html>
<body>
<!--StartFragment--><html><head></head><body><p>Absolutely. Here is a <strong>Dockerfile Hands-On Practice Sheet</strong> in the same format, progressing from <strong>Basic → Intermediate → Advanced → Troubleshooting</strong>, with commands and practical examples.</p><h1>🐳 Dockerfile Hands-On Practice — Questions &amp; Solutions</h1><p><strong>Environment:</strong> Amazon Linux / RHEL / CentOS / Ubuntu<br><strong>Level:</strong> Basic → Intermediate → Advanced → Troubleshooting<br><strong>Goal:</strong> DevOps / Docker Interview Preparation</p><hr><h1>📁 1. Create Your First Dockerfile</h1><p><strong>Question:</strong> Create a Dockerfile using Ubuntu as the base image.</p><p><strong>Solution:</strong></p><p>Create a file named <code inline="">Dockerfile</code>:</p><pre><code class="language-dockerfile">FROM ubuntu:latest</code></pre><p>Build the image:</p><pre><code class="language-bash">docker build -t my-ubuntu .</code></pre><p>Check the image:</p><pre><code class="language-bash">docker images</code></pre><p>Run it:</p><pre><code class="language-bash">docker run -it my-ubuntu bash</code></pre><h3>Remember:</h3><pre><code class="language-text">Dockerfile
    ↓
docker build
    ↓
Docker Image
    ↓
docker run
    ↓
Container</code></pre><hr><h1>2. Dockerfile with a Command</h1><p><strong>Question:</strong> Create an Ubuntu image that displays a message when the container starts.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

CMD ["echo", "Hello from Docker"]</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t hello-docker .</code></pre><p>Run:</p><pre><code class="language-bash">docker run --name hello-container hello-docker</code></pre><p>Output:</p><pre><code class="language-text">Hello from Docker</code></pre><hr><h1>3. Install a Package in Dockerfile</h1><p><strong>Question:</strong> Create an Ubuntu image and install Nginx.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

RUN apt-get update &amp;&amp; apt-get install -y nginx</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t ubuntu-nginx .</code></pre><p>Run:</p><pre><code class="language-bash">docker run -it ubuntu-nginx bash</code></pre><p>Check:</p><pre><code class="language-bash">nginx -v</code></pre><hr><h1>4. Create a Dockerfile for Nginx</h1><p><strong>Question:</strong> Create an Nginx image using the official Nginx image.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM nginx:latest</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t my-nginx .</code></pre><p>Run:</p><pre><code class="language-bash">docker run -d --name web my-nginx</code></pre><p>Check:</p><pre><code class="language-bash">docker ps</code></pre><hr><h1>5. Expose a Port</h1><p><strong>Question:</strong> Create a Dockerfile for Nginx and document port 80.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM nginx:latest

EXPOSE 80</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t my-nginx .</code></pre><p>Run:</p><pre><code class="language-bash">docker run -d -p 8080:80 --name web my-nginx</code></pre><p>Test:</p><pre><code class="language-bash">curl http://localhost:8080</code></pre><h3>Important:</h3><p><code inline="">EXPOSE</code> <strong>does not publish the port</strong>.</p><p>You still need:</p><pre><code class="language-bash">-p 8080:80</code></pre><hr><h1>6. Copy a File into the Image</h1><p><strong>Question:</strong> Create a custom HTML page and copy it into Nginx.</p><p>Create:</p><pre><code class="language-text">index.html</code></pre><p>Content:</p><pre><code class="language-html">&lt;h1&gt;Hello from My Docker Application&lt;/h1&gt;</code></pre><p>Dockerfile:</p><pre><code class="language-dockerfile">FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t custom-nginx .</code></pre><p>Run:</p><pre><code class="language-bash">docker run -d -p 8080:80 --name web custom-nginx</code></pre><p>Test:</p><pre><code class="language-bash">curl http://localhost:8080</code></pre><hr><h1>7. COPY vs ADD</h1><p><strong>Question:</strong> What is the difference between <code inline="">COPY</code> and <code inline="">ADD</code>?</p><h3>COPY</h3><p>Used primarily to copy files/directories:</p><pre><code class="language-dockerfile">COPY index.html /usr/share/nginx/html/</code></pre><h3>ADD</h3><p>Can additionally handle features such as local tar archive extraction and certain URL-related behavior.</p><p>Example:</p><pre><code class="language-dockerfile">ADD app.tar.gz /app/</code></pre><h3>Interview answer:</h3><blockquote><p>"I prefer COPY for normal file copying because it is simpler and more predictable. I use ADD only when I specifically need its additional functionality."</p></blockquote><hr><h1>8. Set Working Directory</h1><p><strong>Question:</strong> Set <code inline="">/app</code> as the working directory.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

WORKDIR /app</code></pre><p>Now commands such as:</p><pre><code class="language-dockerfile">RUN pwd</code></pre><p>will execute from:</p><pre><code class="language-text">/app</code></pre><hr><h1>9. Create a File Using RUN</h1><p><strong>Question:</strong> Create <code inline="">/app/test.txt</code> while building the image.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

WORKDIR /app

RUN echo "Hello Docker" &gt; test.txt</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t file-demo .</code></pre><p>Check:</p><pre><code class="language-bash">docker run --rm file-demo cat /app/test.txt</code></pre><hr><h1>10. Set Environment Variables</h1><p><strong>Question:</strong> Set <code inline="">APP_ENV=production</code> inside the image.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

ENV APP_ENV=production</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t env-demo .</code></pre><p>Run:</p><pre><code class="language-bash">docker run --rm env-demo env</code></pre><p>You should see:</p><pre><code class="language-text">APP_ENV=production</code></pre><hr><h1>11. Override Environment Variable</h1><p><strong>Question:</strong> Override the Dockerfile environment variable when starting the container.</p><p>Dockerfile:</p><pre><code class="language-dockerfile">FROM ubuntu:latest

ENV APP_ENV=production</code></pre><p>Run:</p><pre><code class="language-bash">docker run --rm -e APP_ENV=development env-demo</code></pre><p>Check:</p><pre><code class="language-bash">docker run --rm -e APP_ENV=development env-demo env</code></pre><p>The container will use:</p><pre><code class="language-text">APP_ENV=development</code></pre><h3>Remember:</h3><pre><code class="language-text">Dockerfile ENV
      ↓
Can be overridden
      ↓
docker run -e</code></pre><hr><h1>12. Use ARG During Build</h1><p><strong>Question:</strong> Pass an application version during image build.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

ARG APP_VERSION=1.0

RUN echo "Application version: $APP_VERSION"</code></pre><p>Build:</p><pre><code class="language-bash">docker build --build-arg APP_VERSION=2.0 -t app:v2 .</code></pre><h3>Difference:</h3><pre><code class="language-text">ARG → Build time
ENV → Runtime</code></pre><p>This is a very common interview question.</p><hr><h1>13. CMD Instruction</h1><p><strong>Question:</strong> Create a Dockerfile that starts Nginx.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM nginx:latest

CMD ["nginx", "-g", "daemon off;"]</code></pre><h3>Important:</h3><p><code inline="">CMD</code> provides the <strong>default command</strong>.</p><p>It can be overridden when running the container.</p><hr><h1>14. ENTRYPOINT Instruction</h1><p><strong>Question:</strong> Create a Dockerfile that always runs a specific application.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

ENTRYPOINT ["echo"]</code></pre><p>Run:</p><pre><code class="language-bash">docker run --rm entrypoint-demo "Hello Docker"</code></pre><p>Output:</p><pre><code class="language-text">Hello Docker</code></pre><h3>CMD vs ENTRYPOINT</h3><pre><code class="language-text">CMD
 ↓
Default command/arguments
Can easily be overridden

ENTRYPOINT
 ↓
Main executable
Designed to be harder to override</code></pre><hr><h1>15. CMD + ENTRYPOINT Together</h1><p><strong>Question:</strong> Use <code inline="">ENTRYPOINT</code> to define the executable and <code inline="">CMD</code> for the default argument.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM ubuntu:latest

ENTRYPOINT ["echo"]

CMD ["Hello Docker"]</code></pre><p>Run:</p><pre><code class="language-bash">docker run --rm my-image</code></pre><p>Output:</p><pre><code class="language-text">Hello Docker</code></pre><p>Override CMD:</p><pre><code class="language-bash">docker run --rm my-image "Hello DevOps"</code></pre><p>Output:</p><pre><code class="language-text">Hello DevOps</code></pre><hr><h1>16. Create a Python Docker Image</h1><p><strong>Question:</strong> Create a Dockerfile for a simple Python application.</p><p>Project:</p><pre><code class="language-text">python-app/
├── Dockerfile
└── app.py</code></pre><p><code inline="">app.py</code>:</p><pre><code class="language-python">print("Hello from Python Docker")</code></pre><p>Dockerfile:</p><pre><code class="language-dockerfile">FROM python:3.12

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t python-app .</code></pre><p>Run:</p><pre><code class="language-bash">docker run --rm python-app</code></pre><hr><h1>17. Create a Node.js Docker Image</h1><p><strong>Question:</strong> Create a Dockerfile for a Node.js application.</p><p>Example:</p><pre><code class="language-dockerfile">FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]</code></pre><h3>Why copy <code inline="">package*.json</code> first?</h3><p>Docker can reuse the cached dependency-installation layer if application source code changes but dependencies don't.</p><hr><h1>18. Optimize Dockerfile Layer Caching</h1><p><strong>Question:</strong> Your Node.js Docker build is taking too long. How would you optimize it?</p><h3>Bad approach:</h3><pre><code class="language-dockerfile">COPY . .

RUN npm install</code></pre><p>Every source-code change can invalidate the layer before <code inline="">npm install</code>.</p><h3>Better approach:</h3><pre><code class="language-dockerfile">COPY package*.json ./

RUN npm install

COPY . .</code></pre><h3>Interview answer:</h3><blockquote><p>"I order Dockerfile instructions from less frequently changing files to more frequently changing files so Docker can maximize layer caching."</p></blockquote><hr><h1>19. Create a <code inline="">.dockerignore</code></h1><p><strong>Question:</strong> Prevent unnecessary files from being copied into the Docker image.</p><p>Create:</p><pre><code class="language-text">.dockerignore</code></pre><p>Example:</p><pre><code class="language-text">.git
.gitignore
node_modules
*.log
.env
README.md</code></pre><p>Then:</p><pre><code class="language-dockerfile">COPY . .</code></pre><p>Docker won't send ignored files as part of the build context.</p><h3>Why?</h3><ul><li><p>Smaller build context</p></li><li><p>Faster builds</p></li><li><p>Smaller image</p></li><li><p>Avoid accidentally including sensitive/unnecessary files</p></li></ul><hr><h1>20. Run Dockerfile as Non-Root User</h1><p><strong>Question:</strong> Create a container that runs the application as a non-root user.</p><p>Example:</p><pre><code class="language-dockerfile">FROM ubuntu:latest

RUN useradd -m appuser

WORKDIR /app

COPY app.sh .

RUN chmod +x app.sh

USER appuser

CMD ["./app.sh"]</code></pre><h3>Why?</h3><p>Running applications as non-root improves container security.</p><hr><h1>🏗️ Intermediate — Multi-Stage Builds</h1><h2>21. Create a Multi-Stage Dockerfile</h2><p><strong>Question:</strong> Build an application in one image and run it using a smaller runtime image.</p><p>Example:</p><pre><code class="language-dockerfile">FROM golang:1.25 AS builder

WORKDIR /app

COPY . .

RUN go build -o myapp

FROM ubuntu:latest

WORKDIR /app

COPY --from=builder /app/myapp .

CMD ["./myapp"]</code></pre><h3>Flow:</h3><pre><code class="language-text">Builder Image
     ↓
Compile Application
     ↓
Binary
     ↓
Runtime Image
     ↓
Run Application</code></pre><h3>Benefit:</h3><p>The final image doesn't need all the build tools.</p><hr><h1>22. Create a Production-Ready Nginx Dockerfile</h1><p><strong>Question:</strong> Create an Nginx image serving a custom webpage.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80</code></pre><p>Build:</p><pre><code class="language-bash">docker build -t production-nginx .</code></pre><p>Run:</p><pre><code class="language-bash">docker run -d \
  --name web \
  -p 8080:80 \
  production-nginx</code></pre><p>Test:</p><pre><code class="language-bash">curl http://localhost:8080</code></pre><hr><h1>23. Add a Health Check</h1><p><strong>Question:</strong> Add a Docker health check to an Nginx container.</p><p><strong>Solution:</strong></p><pre><code class="language-dockerfile">FROM nginx:alpine

COPY index.html /usr/share/nginx/html/

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -q --spider http://localhost/ || exit 1</code></pre><p>Check:</p><pre><code class="language-bash">docker ps</code></pre><p>or:</p><pre><code class="language-bash">docker inspect &lt;container&gt;</code></pre><hr><h1>🔍 Dockerfile Troubleshooting Scenarios</h1><h2>24. Docker Build Fails</h2><p><strong>Question:</strong> <code inline="">docker build</code> is failing. What will you check?</p><p><strong>Commands:</strong></p><pre><code class="language-bash">docker build -t myapp .</code></pre><p>Check:</p><pre><code class="language-bash">docker images
docker ps -a</code></pre><p>Review:</p><ul><li><p>Dockerfile syntax</p></li><li><p>Base image</p></li><li><p>COPY source paths</p></li><li><p>RUN commands</p></li><li><p>Build context</p></li><li><p>Package installation</p></li><li><p>Network access</p></li><li><p>Permissions</p></li></ul><hr><h1>25. COPY Failed</h1><p><strong>Question:</strong> You receive:</p><pre><code class="language-text">COPY failed: file not found</code></pre><p>What will you check?</p><h3>Check project structure:</h3><pre><code class="language-bash">ls -la</code></pre><p>Example:</p><pre><code class="language-text">project/
├── Dockerfile
└── index.html</code></pre><p>Dockerfile:</p><pre><code class="language-dockerfile">COPY index.html /app/</code></pre><p>Build from the correct directory:</p><pre><code class="language-bash">docker build -t myapp .</code></pre><h3>Important:</h3><p>The <code inline="">.</code> is the <strong>build context</strong>.</p><hr><h1>26. Container Starts and Immediately Stops</h1><p><strong>Question:</strong> You built the image successfully, but the container immediately exits. Why?</p><p>Check:</p><pre><code class="language-bash">docker ps -a</code></pre><p>Then:</p><pre><code class="language-bash">docker logs &lt;container&gt;</code></pre><p>Also:</p><pre><code class="language-bash">docker inspect &lt;container&gt;</code></pre><h3>Common reason:</h3><p>The container's main process has finished.</p><p>For example:</p><pre><code class="language-dockerfile">FROM ubuntu
CMD ["echo", "Hello"]</code></pre><p>The command completes, so the container exits.</p><hr><h1>27. Application Works on Host but Not Inside Container</h1><p><strong>Question:</strong> Application works on the server but not inside the container. What will you check?</p><p>I would check:</p><pre><code class="language-bash">docker logs &lt;container&gt;
docker inspect &lt;container&gt;
docker exec -it &lt;container&gt; sh</code></pre><p>Then verify:</p><ul><li><p>Application listening address</p></li><li><p>Port</p></li><li><p>Environment variables</p></li><li><p>Dependencies</p></li><li><p>DNS</p></li><li><p>Network connectivity</p></li><li><p>File permissions</p></li><li><p>Configuration</p></li></ul><p>A common issue is the application listening only on:</p><pre><code class="language-text">127.0.0.1</code></pre><p>instead of:</p><pre><code class="language-text">0.0.0.0</code></pre><p>inside the container.</p><hr><h1>28. Docker Image Is Too Large</h1><p><strong>Question:</strong> Your Docker image is 2 GB. How would you reduce it?</p><p>I would:</p><ul><li><p>Use a smaller base image where appropriate.</p></li><li><p>Use multi-stage builds.</p></li><li><p>Remove unnecessary packages.</p></li><li><p>Use <code inline="">.dockerignore</code>.</p></li><li><p>Avoid unnecessary files.</p></li><li><p>Combine appropriate package installation/cleanup steps.</p></li><li><p>Copy only required artifacts into the runtime image.</p></li></ul><p>Check image size:</p><pre><code class="language-bash">docker images</code></pre><hr><h1>29. Dockerfile Contains a Password</h1><p><strong>Question:</strong> Developer has added a database password directly into the Dockerfile. What would you do?</p><p>I would <strong>not hard-code secrets</strong> in the Dockerfile.</p><p>Bad:</p><pre><code class="language-dockerfile">ENV DB_PASSWORD=MyPassword123</code></pre><p>Instead, use an appropriate secrets mechanism.</p><p>For example, at runtime:</p><pre><code class="language-bash">docker run -e DB_PASSWORD="$DB_PASSWORD" myapp</code></pre><p>For production Kubernetes/EKS workloads, I would use Kubernetes Secrets or an external secrets solution integrated with a proper secrets manager.</p><hr><h1>30. Production Deployment Scenario</h1><h3>Question:</h3><p><strong>"You have a Dockerfile for a Java application. The image is 1.5 GB and takes 10 minutes to build. How would you optimize it for production?"</strong></p><h3>Strong interview answer:</h3><blockquote><p>"First, I would analyze the Dockerfile and identify unnecessary layers and dependencies. I would use a multi-stage build so the compilation tools remain in the builder stage and only the application artifact and required runtime dependencies are copied into the final image. I would use an appropriate lightweight runtime image, optimize the order of COPY and RUN instructions to improve layer caching, create a <code inline="">.dockerignore</code>, and avoid unnecessary files and packages. I would also run the application as a non-root user and scan the final image for vulnerabilities."</p></blockquote><p>That answer covers <strong>performance + size + caching + security</strong>.</p><hr><h1>📌 Dockerfile Instruction Revision</h1>
Instruction | Purpose
-- | --
FROM | Select base image
RUN | Execute command during build
COPY | Copy files into image
ADD | Copy/add files with additional behavior
WORKDIR | Set working directory
ENV | Set environment variable
ARG | Build-time variable
EXPOSE | Document container port
CMD | Default command
ENTRYPOINT | Main executable
USER | Set container user
HEALTHCHECK | Define container health check
VOLUME | Define mount point

<hr><h1>🧠 Dockerfile Memory Map</h1><pre><code class="language-text">FROM
 ↓
Which BASE IMAGE?

RUN
 ↓
What should happen DURING BUILD?

COPY
 ↓
What FILES should enter the IMAGE?

WORKDIR
 ↓
Where should I WORK?

ENV
 ↓
What ENVIRONMENT VARIABLE?

ARG
 ↓
What BUILD-TIME VARIABLE?

EXPOSE
 ↓
Which PORT does the application use?

USER
 ↓
Which USER should run the application?

ENTRYPOINT
 ↓
What is the MAIN APPLICATION?

CMD
 ↓
What is the DEFAULT ARGUMENT/COMMAND?

HEALTHCHECK
 ↓
Is the CONTAINER HEALTHY?</code></pre><hr><h1>🔥 Complete Dockerfile Practice Flow</h1><p>Practice these in this exact order:</p><pre><code class="language-text">1. Create Dockerfile
       ↓
2. FROM
       ↓
3. RUN
       ↓
4. COPY
       ↓
5. WORKDIR
       ↓
6. ENV / ARG
       ↓
7. EXPOSE
       ↓
8. CMD
       ↓
9. ENTRYPOINT
       ↓
10. USER
       ↓
11. HEALTHCHECK
       ↓
12. .dockerignore
       ↓
13. Build Image
       ↓
docker build
       ↓
14. Run Container
       ↓
docker run
       ↓
15. Troubleshoot
       ↓
docker logs
docker inspect
docker exec
       ↓
16. Optimize
       ↓
Multi-stage Build
Layer Caching
Smaller Base Image</code></pre><h2>🎯 Interview Must-Know Topics</h2><p>If you're preparing for a <strong>DevOps interview</strong>, make sure you can explain these without looking at notes:</p><ol><li><p><strong>Dockerfile vs Docker Image vs Container</strong></p></li><li><p><strong>RUN vs CMD vs ENTRYPOINT</strong></p></li><li><p><strong>COPY vs ADD</strong></p></li><li><p><strong>ARG vs ENV</strong></p></li><li><p><strong>EXPOSE vs <code inline="">-p</code></strong></p></li><li><p><strong>Docker layer caching</strong></p></li><li><p><strong>Multi-stage builds</strong></p></li><li><p><strong><code inline="">.dockerignore</code></strong></p></li><li><p><strong>Container exits immediately</strong></p></li><li><p><strong>Image optimization</strong></p></li><li><p><strong>Running containers as non-root</strong></p></li><li><p><strong>Dockerfile security</strong></p></li><li><p><strong>Health checks</strong></p></li><li><p><strong>Build context</strong></p></li><li><p><strong>Production Dockerfile optimization</strong></p></li></ol><p>This gives you a solid Dockerfile foundation before moving into <strong>Docker Compose → Docker networking → Docker volumes → private registries/ECR → CI/CD → Kubernetes/EKS deployment</strong>.</p></body></html><!--EndFragment-->
</body>
</html>