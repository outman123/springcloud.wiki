# 前言
对于分布式，我们需要从以下几个方面来认识和学习，即如何调用微服务（api网关），微服务之间的通信（rpc或restful方式），微服务的管理（eureka）、配置(config)、异常阻塞处理（hystrix）等。
Dubbo和springcloud是两种现在的主流分布式架构，最大的区别在于两者的服务之间通信的协议不同（rpc和http）。相较于dubbo，springcloud提供更加全面的配套组件，从而可以提供一站式架构搭建，功能齐全，更加方便。     
该项目是一个基于springcloud的微服务入门级项目，主要目的是对初学的springcloud的架构一个基本的了解并加以记录，所以其中几乎没有涉及业务代码。springboot的版本为2.0以上。
# 项目组成基本介绍
该项目中主要有8分服务，主要可以分成三类：服务注册与发现中心，服务提供者和服务消费者。
springcloud-dependencies子模块提供所有服务的公共依赖pom文件。     

springcloud-euraka微服务功能是进行所有服务的注册和发现管理，是服务消费者和服务提供者的中介。     

springcloud-service-admin微服务模块是一个服务提供者，这里的demo比较简单，仅仅只是返回请求的数据。     

springcloud-web-admin-ribbon微服务模块是一个基于ribbon的服务消费者，主要是调用了springcloud-service-admin这个服务，返回get请求的json数据，并且实现负载均衡。      

springcloud-web-admin-feign微服务模块是一个基于feign的服务消费者，与上个服务的功能相同，但feign集成了ribbon，所以feign的功能更加强大，使用更多。     

springcloud-zuul模块是一个服务提供者，实现api网关理由转发和请求过滤。由于服务数量较多（小公司项目的服务上百。大公司服务上万）而且每个服务的端口不同，所以客户端访问服务的地址是需要进行统一url前缀，配置zuul组件实现不同地址间的路由转发。除此之外，利用zuulfilter实现有权限的请求的过滤（比如需要登陆后才能进行的请求）。         

springcloud-config模块也是一个服务提供者，为了进行所有服务的配置的分布式管理，从而实现云配置。由于服务较多，相似的配置也较多而且所以为了区分开发环境（dev）、测试环境（test）和生产环境（prod）提高开发效率和可用性，所有需要将原来服务的本地的application配置文件存放到远程仓库中，原来的服务再调用远程仓库地址下的配置文件。在该项目中，只是将ribbon微服务模块进行了云配置，并且远程仓库中设置了web-admin-ribbon-dev(开发环境下)和web-admin-ribbon-prod(生成环境下)。     

config文件夹就是远程分布式配置仓库。    

springcloud-zipkin模块也是一个注册在eureka的服务提供者，主要是进行服务链式追踪，并在网页上以图形显示出服务之间的依赖关系。    

注意服务启动顺序：注册与发现中心——>分布式配置中心——>服务提供者——>服务消费者——>api网关