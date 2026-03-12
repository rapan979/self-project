FROM alpine:latest AS build
WORKDIR /app
COPY index.html .

FROM nginx:alpine
COPY --from=build /app/index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
