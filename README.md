# grahql
<!-- initial draft, gather from educative, https://www.educative.io/courses/full-stack-applications-with-graphql/what-is-graphql -->
Before we dive into graphql, what problems it solve , why
**Rest:**
In nutshell, rest is used resoource( book) and method (HTTP , PUT,GET..)
**Under-fetch problem**
If client want additional info about book details, he has to make more calls to get calls
**Over-fetch problem**
if client want to only specific info, we just need to provide some details, but rest provide full details. Condier , app is using by tv, mobile, web brower. Depends on the size we need to display.

**Solution:**
Defining the aspect of GraphQL, Instead of structuring API around resource and methods, GraphQL force us to think our data as network of interconnected objects (graph).

The way client queries the data using graphQL differ from rest, instead of exposing multiple endpoints, GraphQL expose only single endpoint. A client can send all queries to that endpoint

The GraphQL accomplish three important tasks:
1. query
2. Mutaion
3. Subscribe for realtime updates from backend

