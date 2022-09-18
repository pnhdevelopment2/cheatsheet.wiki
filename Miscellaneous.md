## PNG or JPG

- https://i.stack.imgur.com/Ow8RZ.png

## Chrome live debug

- https://www.youtube.com/watch?v=LV5iqFIskLU
- https://www.youtube.com/watch?v=LV5iqFIskLU
- https://www.youtube.com/watch?v=Ucs34BkfPB0
- https://developers.google.com/web/updates/2015/05/port-forwarding

## Force HTTPS using .htaccess

Insert the following lines of code in the .htaccess file:
```
RewriteEngine On
RewriteCond %{HTTPS} off
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```
IMPORTANT: If you have some existing code in your .htaccess, make sure that RewriteEngine On is not repeated twice. In case the line already exists, simply copy the rest of the code without it.

Forcing HTTPS on a Specific Domain:
```
RewriteEngine On 
RewriteCond %{HTTP_HOST} ^yourdomain1.com [NC] 
RewriteCond %{HTTPS} off 
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```
Forcing HTTPS on a Specific Folder:
```
RewriteEngine On 
RewriteCond %{HTTPS} off 
RewriteRule ^(folder1|folder2|folder3) https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
```
## Package managers

- Learn webpack, yarn, gulp, grunt
- Learn Redux, context api, apollo (graphQL client)
- Learn immutable state, stores, reducers, mutations, getters, actions, observables

## Learning AWS

- https://aws.amazon.com/getting-started/
- https://cloudacademy.com/blog/3-great-tips-to-start-learning-amazon-web-services/
- https://medium.com/@tanyaselvog/100-days-of-learning-aws-c80f5cbd448c
- https://aws.amazon.com/training/learning-paths/
- https://cloudacademy.com/blog/aws-certified-solutions-architect-associate-study-guide/
- https://www.quora.com/Where-and-how-do-I-start-learning-for-AWS-as-a-beginner-no-hands-on-experience
- https://www.quora.com/How-do-I-start-with-AWS-Do-I-have-to-learn-anything-before-it
- https://www.quora.com/What-is-the-best-approach-to-learning-AWS-Cloud

## Internet of things (IoT)

The Internet of things (IoT) is the network of devices, vehicles, and home appliances that contain electronics, software, actuators, and connectivity which allows these things to connect, interact and exchange data.

IoT involves extending Internet connectivity beyond standard devices, such as desktops, laptops, smartphones and tablets, to any range of traditionally dumb or non-internet-enabled physical devices and everyday objects. Embedded with technology, these devices can communicate and interact over the Internet, and they can be remotely monitored and controlled.
Service-Oriented Architecture

A service-oriented architecture is essentially a collection of services. These services communicate with each other. The communication can involve either simple data passing or it could involve two or more services coordinating some activity. Some means of connecting services to each other is needed.

## Microservices

- Services are fine-grained and the protocols are lightweight.
- The benefit of decomposing an application into different smaller services is that it improves modularity.
- Services in a microservice architecture are independently deployable.

Services can be implemented using different programming languages, databases, hardware and software environment, depending on what fits best.[1]. This does not mean that a single microservice is written in a patchwork of programming languages. While it is almost certainly the case that different components that the service is composed of, will require different languages or API's (example, the web server layer may be in Java or Javascript, but the database may use SQL to communicate to an RDBMS), this is really reflective of a comparison to the monolithic architecture style. If a monolithic application were to be re-implemented as a set of microservices, then the individual services could pick their own implementing languages. So one microservice could pick Java for the web layer, and another microservice could pick a Node.js based implementation, but within each microservice component, the implementing language would be unifor

A Microservice is not a layer within a monolithic application (example, the web controller, or the backend-for-frontend[10]).

Naturally enforces a modular structure. Lends itself to a continuous delivery software development process. A change to a small part of the application only requires rebuilding and redeploying only one or a small number of servic

It is quite common for such an architectural style to be adopted for cloud-native applications, and applications using lightweight container deployment.