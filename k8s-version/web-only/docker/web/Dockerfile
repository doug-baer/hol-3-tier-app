# docker/web/Dockerfile
FROM nginx:alpine

RUN mkdir -p /etc/nginx/certs

COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80 443

CMD ["nginx", "-g", "daemon off;"]