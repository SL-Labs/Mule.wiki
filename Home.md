Welcome to the Mule wiki!
Implementing API-Led Connectivity with Anypoint Platform

Introduction

Use Mule Anypoint Platform to implement API Led connectivity and to take an API through its complete life cycle.

API Complete Life cycle : design, build deploy manage & govern

Use Anypoint studio to build and debug integrations & API implementations

Use Dataweave to transform data (mules own powerfull transformation language)

api objectives

Introduction to API-led Connectivity

traditional integration project

traditional integration project pros cons

traditional integration project problem

api led connectivity approach

api led connectivity led approach pros

api led connectivity future proof

api led connectivity future proof

api led connectivity future proof

api led connectivity future proof Building block of MSA

API Led Connectivity is similar to Microservices architecture where you isolate or separate each layers of your application as API so that they can be re used.

Microservices is like building services around a specific entity or object. A single service with multiple opearations as long as all these operations can be grouped together either fuctionally or logically. Example Cutomer Microservices. All operation relating to customer can be exposed as one single service which can bring data about customer along from various systems.

Cons : Loosely Coupled, Resuable Components as API & Services for accessing data & Resources.

Introducing APIs and web services

what is api?

API is similar to interface concept in java where you define the contract (available operations/methods, method signature like input, output, data type) and publish it to the outside world. so that at later point in time some other system can integrate and communicate with our application via API

Pros of API is that its give you an abstraction layer and hides the internal logic. This allows us to change the underlying code in the future behind the scenes without changing how people call it.

An API gateway can act as an proxy for the actual weservice and it controlls whats goes in & comes out. This helps us to provide or implemenmt some security features like restricted access and usage.

Understanding web services

A webservice is an actual implementation of an API.
what is webservices ?

rules of webservice communication

types of webservices

SOAP Webservices

Provide a mechanism for system to interact with other system using interface or contract document (i.e, WSDL) using SOAP protocol.

SOAP protocol is a XML based protocol that defines the message architecture, message format, Service transport protocol (like http, jms)

SOAP messages are typically sent over http (other protocols can be used though) and soap request is sent as the body of an HTTP POST

SOAP request and response is always in xml format

SOAP request and response are sent in SOAP Envelope