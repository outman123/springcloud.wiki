# 前言
对于分布式，我们需要从以下几个方面来认识和学习，即如何调用微服务（api网关），微服务之间的通信（rpc或restful方式），微服务的管理（eureka）、配置(config)、异常阻塞处理（hystrix）等。
Dubbo和springcloud是两种现在的主流分布式架构，最大的区别在于两者的服务之间通信的协议不同（rpc和http）。相较于dubbo，springcloud提供更加全面的配套组件，从而可以提供一站式架构搭建，功能齐全，更加方便。     
该项目是一个基于springcloud的微服务入门级项目，主要目的是对初学的springcloud的架构一个基本的了解并加以记录，所以其中几乎没有涉及业务代码。springboot的版本为2.0以上。
# 项目成分基本介绍
该项目中主要有8分服务，主要可以分成三类：服务注册与发现中心，服务提供者和服务消费者。
springcloud-dependencies子模块提供所有服务的公共依赖pom文件。   
springcloud-euraka微服务功能是进行所有服务的注册和发现管理，是服务消费者和服务提供者的中介。   
springcloud-service-admin微服务模块是一个服务提供者，这里的demo比较简单，仅仅只是返回请求的数据。   
springcloud-web-admin-ribbon微服务模块是一个基于ribbon的服务消费者，主要是调用了springcloud-service-admin这个服务，返回get请求的json数据，并且实现负载均衡。    
springcloud-web-admin-feign微服务模块是一个基于feign的服务消费者，与上个服务的功能相同，但feign集成了ribbon，所以feign的功能更加强大，使用更多。   
springcloud-