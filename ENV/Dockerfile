FROM almalinux:9  
RUN dnf install nginx -y
ENV  course="DevOps" \
     trainer="SIVA GARU" \
     duration="1 month"     
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
