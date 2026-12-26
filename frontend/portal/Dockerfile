FROM nginxinc/nginx-unprivileged:1.27-alpine
USER root
RUN apk upgrade --no-cache
USER 101
COPY index.html /usr/share/nginx/html/index.html
COPY nginx-k8s.conf /etc/nginx/conf.d/default.conf
USER 101
EXPOSE 8080
