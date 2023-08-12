---
목차
1. [📌 Overview](#Overview)
2. [📌 What is Redis](#What-is-Redis)
3. [📌 Data Structure](#Data-Structure)
4. [📌 Java Map 자료형에 저장하지 않는 이유](#Java-Map-자료형에-저장하지-않는-이유)
5. [📌 어디서 쓰이나 ?](#어디서-쓰이나-?)
6. [📌 Single Threaded](#Single-Threaded)
7. [📌 Memory 관리](#Memory-관리)
8. [📌 응용 Keywords](#응용-Keywords)
---
# Reference
- [[10분 테코톡] 🤔디디의 Redis](https://www.youtube.com/watch?v=Gimv7hroM8A&ab_channel=%EC%9A%B0%EC%95%84%ED%95%9C%ED%85%8C%ED%81%AC)

# Overview
- Redis(Remote Dictionary Server)
  - 원격 key-value형태의 DB 서버
- 32bit CPU에서 integer 범위는 이십억.. 까지인데, 이를 넘어가면 문제가 생길 수 있음 (ex 쿠팡)
  - int에서 long 으로 type을 변경한 업데이트 패치가 있었음.

# What is Redis
- Remote dictionary server
- Database, ***Cache***, Message broker
- ***In-memory***

## Chace ?
- 결과를 미리 저장했다가 빠르게 사용하고자 할때 사용하는 저장 방법
- Computer에서는 CPU Register > CPU Cache > Main Memory(DRAM) > Storage (SSD, HDD) 순서로 빠르게 데이터에 Access할 수 있다.
  - Cache는 12MB 정도, DB로 사용하기는 좀 적음
  - DRAM의 경우 16GB 정도, 휘발성
  - Storage 512GB 정도, 느리지만 저렴 및 큰용량, 비휘발성
- 기술의 진보를 믿고 자주 접근하고, 덜 바귀는 데이터를 저장하고자 하면서 In-memory 기반 DB가 나온 것이다.

# Data Structure
- Collection 자료 구조 제공
  - value type으로 Linked List, Hash Set, Sorted Set, Hash Map 등 사용

# Java Map 자료형에 저장하지 않는 이유
- 각 서버마다 Map으로 저장 시, Consistency문제가 발생. 이는 각 서버가 독립적인 정보를 갖고 있어 일관적인 정보가 아님. 
- Multi-thread 환경에서 race condition도 발생할 수 있음.
  - Redis는 Single Thread를 사용하여 해결
  - Redis 자료 구조는 Atomic Critical Section 에 대한 동기화 제공

# 어디서 쓰이나 ?
- 여러 서버에서 데이터 공유할 때
- Single 서버라면, Atomic 자료구조나 Cache 용으로 사용
## 주의할 점
- Single Thread이므로 시간 복잡도 고려 필요

# Single-Threaded
- I/O Bounded work을 하는데 많이 사용되서
- 작업 로직을 단순화하기 위해서
- Command가 너무 오래 걸리면 서버가 닫힐 수 있어 O(N)의 명령어는 주의해서 사용해야함.

# Memory 관리
- Memory 파편화 : 메모리 해제 시 드문 드문 비어있는 공간이 생기는데 연속된 메모리를 필요로하는 프로세스에 대해서 비효율적일 수 있다.
  - 따라서 REIDS 사용시 메모리를 여유있게 사용
- Virtual Memory Swap : Main memory에는 스케줄링된 프로세스 별로 차례로 자원이 할당된다. Single Thread 이므로 REDIS에서 Swap이 자주 발생하는 Job은 좋지 않다.
- Replication - Fork : 데이터 복사 기능 제공. Redis는 휘발성 메모리 공간에 저장하는 방식이므로 이를 제공하고 있는 것이다.
  - slave, disk 등에 복사본을 저장하는 방식을 취한다.
  - 복사 시, 프로세스를 fork를 통해 복사하는 상황이있는데, 메인 메모리를 사용하므로 사용량이 너무 많으면 문제가 발생할 수 있다.

# 응용 Keywords
- Redis Persistent, RDB
- Redis Cluster (Scale-in, out)
- Constant Hash (부하 분산)
- Data Grid
