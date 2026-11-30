# use nginx:alpine as the base image and to serve the frontend
FROM nginx:alpine

#copy the main html page into nginx's defualt web directory
COPY index.html /usr/share/nginx/html/
# copy java scripts file used by the frontend
COPY script.js /usr/share/nginx/html/
# copy the stylesheet used to style the frontend
COPY style.css /usr/share/nginx/html/

# replace the defualt nginx configuration with our project configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# document that the container listens on port 80
EXPOSE 80

# start nginx in the foreground so the container keeps running
CMD ["nginx", "-g", "daemon off;"]
