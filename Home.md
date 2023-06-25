# 目录

## 总览

### 介绍

#### conect API to Data
可以在线用api直接访问数据，发挥数据的价值,云时代的数据湖平台，提升从数据生产到利用整个环节效率

#### 边缘节点部署的数据服务，提升数据访问速度，保证数据使用效率

### 安装

#### 开源

##### 本地edge版本（直接下载roapi）

#### 云托管

##### 本地edge版本

##### 云API版本

### 快速开始

### 版本信息

### 配置信息

## 使用指南

### 数据导入

#### UI上传

#### curl +api对接

#### 数据库连接配置

### 查看数据

### API调用

#### 在线使用

#### 离线分析

##### 直接SQL查询

##### 对接第三方报表工具

## API 和接口 REF

### 控制API

### 使用API

#### proxy

##### POST /auth/login

##### GET /api/{org_id}/organizations

##### GET /api/{org_id}/organizations/token

##### POST /api/{org_id}/organizations/UpdateToken

##### GET /api/{org_id}/summary

#### ingester

##### POST /api/{org_id}/{table_name}/_json

#### task

##### POST /api/{org_id}/_search

#### query

##### POST /api/{org_id}/_search

#### edge_query

##### POST /api/{org_id}/_search

#### meta

##### table

###### GET /api/{org_id}/{stream_name}/schema

###### POST /api/{org_id}/{stream_name}

###### GET /api/{org_id}/table

###### POST /api/{org_id}/{stream_name}/settings

###### DELETE /api/{org_id}/{stream_name}

##### USERS

###### GET /api/{org_id}/users

###### POST /api/{org_id}/users

###### PUT /api/{org_id}/users/{email_id}

###### POST /api/{org_id}/AddUserToOrganization/{email_id}

###### DELETE /api/{org_id}/RemoveUserFromOrganization
/{email_id}

##### cluster

###### GET /healthz

### SQL语法

## 技术架构

### 整体架构

#### proxy结点

##### 完成不同类型请求的路由

#### ingester结点

##### 消息队列的方式进行数据的导入，每批次数据有一时间戳，查询时可根据该时间，保证数据查询的及时性

#### query结点

##### 离线task，master节点完成query解析，并会下发任务到salver节点完成数据计算，并在master节点完成结果汇总

###### 速度慢，计算数据量大

##### 在线query，部署在一组可弹性的serverless服务器上，启动时加载需要提供的online数据，为了达到数据请求的性能，数据加载内存中，并且由单点计算完成

###### 无额外部署，速度中等，单个结点的数据和内存计算

##### 边缘query,用户可部署数据程序到本地，数据会在本地节点按配置和策略完成缓存，并保证数据一致性

###### 速度快，需要额外部署agent，限于本机的计算和内存

##### 三种查询结点，均为无状态节点，可动态弹性伸缩，请联系销售，依据需求来购买

#### meta结点

##### 用户，资源，函数，表，schema等

#### job结点

##### 完成例行数据合并，备份，并针对于指定数据进行倒排索引和向量索引建立，在查询时可以提升速度

#### 对象存储

##### 有状态的数据节点

### 架构图

## 使用费用

## 场景和解决方案

### 上传文件和数据库对接，提供API在线服务

### 数据湖，导入日志数据，文件数据，做统一的访问和管理

### 个人使用，知识库，可进行数据搜索和查询，对接gpt

## 安全

### token管理

### 数据加密

## 竞品比较

### 数据湖产品：

#### 侧重点数据的分发和使用

#### 数据使用效率

### API gateway&DB proxy

#### 数据管理功能

#### 联邦SQL

#### 多种手段保证，数据访问效率

### 报表平台

#### 补充底层的数据能力