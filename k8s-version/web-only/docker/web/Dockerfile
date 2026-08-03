# docker/web/Dockerfile
FROM nginx:alpine
RUN mkdir -p /etc/nginx/certs
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
EXPOSE 80 443
CMD ["nginx", "-g", "daemon off;"]