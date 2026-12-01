0. What is node js  
1. Event loop 
2. Monolithic service Vs Micro service 
3. Async Program
4. authentication vs authorization
5. what is Streaming (download/upload) and  Usage of streams in node JS?
6. jwt Authentication with Node.js

7. performance improvements
8. rest API
9. Do you have knowledge about "Redis"?

10. Elastic search (AWS)
11. What is and Diff between .fork() and .spawn() methods?---->
12. What is Indexing? (PostgreSQL)
13. Which one is better Indexing or Caching() (PostgreSQL)
14. MongoDB vs PostgreSQL then which one is best?
15. What is a callback in node js?
16. Is it possible to achieve multithreading in nodejs?
17. MVC
18. Xlsx - SheetJS 
19. blocking-and-non-blocking-in-node-js 
20. what is single thread in node js why-node-js-is-a-single-threaded-language?
21. How to send email with Nodemailer using Gmail account in Node.js?
22. file uploading-in-node-js
23. cors error  
24. sequelize
25. cluster 
26. Single thread vs child process vs worker threads vs cluster in nodejs
27. Event queue
28. Event-driven programming
29. Asynchronous programming
30. callback hell
31. Promises
32. Middlewares (middleware in express.js ) and types of express middleware with example
33. Security optimizations
34. Performance optimizations
35. Payment gateway integration (stripe) in node

36. social login handle in node js
37. Web push notifications

38. Did mongoDB collection ever has primary and foreign key relation? and mongodb-embedded-documents and model-embedded-one-to-many-relationships-
39. Given simple chat app scenario to design DB schema?
40. index file in Prisma
41. indexes in Database schema
42. html-into-pdf-with-node-js-and-puppeteer
43. async and await
44. Difference between async and promises? Which one is best?
45. AWS Lamda
46. HTTP vs HTTPS explain what exactly happen ?
47. How nodejs architecture works?
48. Node.js ORM(Object Relational Mapping)?
49. How will you do one to many and many to one mapping in Node.js?
50. What is indexing in MongoDB?
51. How will you make the API secure?

52. 
53. How do we do joints in MongoDB?
54. What is query param?
55. How will you add loadbalancer?
56. Prisma ORM 
57. Write code for DB connection.
58. How will you find second largest number in table using query?
59. MongoDB interview questions and answers
60. MongoDB: An introduction
61. postgresql: An introduction
62. simple node js server initialization

---------------------------------------
Callback
Callback hell
Middlewares
Event driven programming
Asynchrounous programming
Event queue
Monolithic vs micro services
What is streaming?
What is REPL Node.js used for?
What is the difference between setimmediate and next tick?
What is REDIS? Did you used redis in your project?
---------------------------------
What is bind and apply in JS?
forEach & for loop , map

Coding Questions
Palindrome in nodejs
Other Than basics
    Worked project related DB schemas and data manipulation techniques

In the video
https://www.youtube.com/watch?v=7npkRw7gMRA

1:12 What is node js?
2:14 Difference between Javascript and NodeJS
3:21 How does NodeJS works?
4:46 Difference between NodeJS and Angular?
6:37 Why is NodeJS single-threaded?
7:35 What are the asynchronous operations supported by NodeJS?
8:19 Difference between synchronous and asynchronous?
9:58 What is the meaning of control flow functions?
10:54 Why is NodeJS so popular?
11:49 What is an Event Loop?
13:51 What are the asynchronous tasks that should occur in an event loop?
14:32 What is the order of execution in a control flow statement?
15:29 What are the input arguments in an asynchronous queue?
15:51 NodeJS disadvantages
17:10 What is the reason to use the event-based model in NodeJS?
17:53 How to import external libraries into NodeJS?
18:40 What does event-driven means? 
19:40 Difference between Ajax and NodeJS
20:16 What is the framework that is used the most in NodeJS?
21:16 Security Implementations in NodeJS
22:49 What is libuv
24:30 Diff between .fork() and .spawn() methods.
 assert
 stubs
 buffer class

# vite
https://vitejs.dev/guide/

# monorepo
https://semaphoreci.com/blog/what-is-monorepo
Swagger API

Single thread vs child process vs worker threads vs cluster in nodejs:

Cluster:
     
    * The cluster module can be used to run multible instance of node.js that can distribute workloads.
    * Worker threads module allows running multiple application threads withins single node.js instance.



0. What is node js  
    https://www.freecodecamp.org/news/what-is-node-js/
    
    * Node.js is an open-source and cross-platform JavaScript runtime environment.
    
    - Node.js is open-source: This means that the source code for Node.js is publicly available. And it's maintained by contributors from all over the world. The Node.js contribution guide shows you how to contribute.

    - Node.js is cross-platform: Node.js is not dependent on any operating system software. It can work on Linux, macOS, or Windows.

    - Node.js is a JavaScript runtime environment: When you write JavaScript code in your text editor, that code cannot perform any task unless you execute (or run) it. And to run your code, you need a runtime environment.
    
    * Node js is a very popular scripting language that is primarily used for server-side-scripting requirements.

    * Node.js allows developers to create both front-end and back-end applications using JavaScript.

1. Event loop 
    * The event loop allows Node.js to perform non-blocking I/O operations despite the fact that JavaScript is single-threaded
    * Features of Event Loop:
     - Event loop is an endless loop, which waits for tasks, executes them and then sleeps until it receives more tasks.
     - The event loop executes tasks from the event queue only when the call stack is empty i.e. there is no ongoing task.
     - The event loop allows us to use callbacks and promises.
     - The event loop executes the tasks starting from the oldest first.



Node.js Event Loop - GeeksforGeeks
An event loop is an endless loop, which waits for tasks, executes them, and then sleeps until it receives more tasks. The event loop executes tasks from the event queue only when the call stack is empty i.e. there is no ongoing task. The event loop allows us to use callbacks and promises.

2. Monolithic service Vs Micro service
    https://blog.logrocket.com/building-microservices-node-js/
    https://www.geeksforgeeks.org/monolithic-vs-microservices-architecture/

    * Monolithic
     - If all the functionalities of a project exist in a single codebase
     - our application in various layers like 
            presentation, 
            service, and 
            persistence and then 
            deploy 
        that codebase as a single jar/war file. 
    
    * DisAdvantage of Monolithic
        - We need to redeploy the whole application, even for a small change.
        - As the size of the application increases, its start-up and deployment time also increases.
        - too large with time and hence, difficult to manage.
        - new developer joining the project, it is very difficult to understand the logic of a large Monolithic application even if his responsibility is related to a single functionality.
        - Relatively easier and simple to develop in comparison to microservices architecture.

    * Advantages of Monolithic
     - Easier to deploy as only a single jar/war file is deployed.

    * Micro service
        -  smaller services that handle a small portion of the functionality and data by communicating with each other directly using lightweight protocols like HTTP. 
        - Microservices are the small services that work together
    
    * Advantages of Micro service

        - It is easy to manage as it is relatively smaller.
        - If there’s any update in one of the microservices, then we need to redeploy only that microservice.
        - Microservices are self-contained and, hence, deployed independently. Their start-up and deployment times are relatively less.
        - It is very easy for a new developer to onboard the project as he needs to understand only a particular microservice providing the functionality he will be working on and not the whole system.
        - If a particular microservice is facing a large load because of the users using that functionality in excess, then we need to scale out that microservice only. Hence, the microservices architecture supports horizontal scaling.
        - Each microservice can use different technology based on the business requirements.
        - If a particular microservice goes down due to some bug, then it doesn’t affect other microservices and the whole system remains intact and continues providing other functionalities to the users.

    * Disadvantages of microservices:
        -  Being a distributed system, it is much more complex than monolithic applications. Its complexity increases with the increase in a number of microservices.

3. Async Program
    - https://www.w3schools.com/js/js_asynchronous.asp

    * In Node.js, asynchronous programming is used to handle I/O operations smoothly, without blocking the execution flow of the program. Asynchronous programming allows multiple tasks to be executed at the same time, improving the overall performance and responsiveness of the application.
    * Async programming is particularly useful when dealing with I/O operations, such as reading or writing to files, making network requests, querying databases, or performing other time-consuming tasks.

4. authentication vs authorization
    - https://www.geeksforgeeks.org/difference-between-authentication-and-authorization/
    - https://medium.com/weekly-webtips/authentication-and-authorization-in-node-js-951b43e006ce#:~:text=In%20simple%20terms%2C%20authentication%20is,what%20they%20have%20access%20to.
    
    * In simple terms, 
     - authentication --> is the process of verifying who a user is, while 
     - authorization --> is the process of verifying what they have access to.

     * Authentication
      - the identity of users are checked for providing the access to the system 
      - It is done before the authorization process.
      - It needs usually the user’s login details.
      - Authentication determines whether the person is user or not.
      - Generally, transmit information through an ID Token.
      - Popular Authentication Techniques --> Password-Based Authentication ,Passwordless Authentication , 2FA/MFA (Two-Factor Authentication / Multi-Factor Authentication) ,Single sign-on (SSO) , Social authentication


    * Authorization
        - user’s authorities are checked for accessing the resources.
        - Generally, transmit information through an Access Token.
        - The OAuth 2.0 protocol governs the overall system of user authorization process.
        - Popular  Authorization Techniques --> Role-Based Access Controls (RBAC), SON web token (JWT) Authorization, SAML Authorization, OpenID Authorization, OAuth 2.0 Authorization

5. what is Streaming (download/upload) and  Usage of streams in node JS? 
    
    * Video streaming 
        - https://www.geeksforgeeks.org/how-to-build-video-streaming-application-using-node-js/
        - https://www.tutorialspoint.com/nodejs/nodejs_streams.htm
        
    * fs.createReadStream 
    * fs.createWriteStream
    * readerStream.pipe(writerStream);
    * Streams are objects that let you read data from a source or write data to a destination in continuous fashion. In Node.js, there are four types of streams −

        - Readable − Stream which is used for read operation.

        - Writable − Stream which is used for write operation.

        - Duplex − Stream which can be used for both read and write operation.

        - Transform − A type of duplex stream where the output is computed based on input.

    * Each type of Stream is an EventEmitter  For example, some of the commonly used events are −

        - data − This event is fired when there is data is available to read.

        - end − This event is fired when there is no more data to read.

        - error − This event is fired when there is any error receiving or writing data.

        - finish − This event is fired when all the data has been flushed to underlying system.

    * Advantages of Streams over other data handling methods:
        - Time Efficient: We don’t have to wait until entire file has been transmitted. We can start processing data as soon as we have it.
        - Memory Efficient: We don’t have to load huge amount of data in memory before we start processing.
   
   
    let tokenHeaderKey = process.env.TOKEN_HEADER_KEY;
    let jwtSecretKey = process.env.JWT_SECRET_KEY;
  
    try {
        const token = req.header(tokenHeaderKey);
  
        const verified = jwt.verify(token, jwtSecretKey);
        if(verified){
            return res.send("Successfully Verified");
        }else{
            // Access Denied
            return res.status(401).send(error);
        }
    } catch (error) {
        // Access Denied
        return res.status(401).send(error);
    }


6. jwt Authentication with Node.js
    -  https://www.simplilearn.com/tutorials/nodejs-tutorial/jwt-authentication
    *  is an open standard for securely transferring data within parties using a JSON object. 
    * One of the major benefits of using JSON Web Tokens is that authentication and authorization can be abstracted away from your application server and delegated to a third party provider. That means you can save your deployment server some extra overhead, which could lead to better performance and less resource usage.

    Code example
    * env file
        PORT = 5000
        JWT_SECRET_KEY = gfg_jwt_secret_key
        TOKEN_HEADER_KEY = gfg_token_header_key
    * Create Route for Generating JWT
        Creating a ‘post’ request that sends the JWT token in the response.

        app.post("/user/generateToken", (req, res) => {
            // Validate User Here
            // Then generate JWT Token
        
            let jwtSecretKey = process.env.JWT_SECRET_KEY;
            let data = {
                time: Date(),
                userId: 12,
            }
        
            const token = jwt.sign(data, jwtSecretKey);
        
            res.send(token);
        });

    * Create Route for Validating JWT and Creating a ‘get’ request that contains the JWT token in the header and sends verification status as a response.

        app.get("/user/validateToken", (req, res) => {
            // Tokens are generally passed in the header of the request
            // Due to security reasons.
        
            let tokenHeaderKey = process.env.TOKEN_HEADER_KEY;
            let jwtSecretKey = process.env.JWT_SECRET_KEY;
        
            try {
                const token = req.header(tokenHeaderKey);
        
                const verified = jwt.verify(token, jwtSecretKey);
                if(verified){
                    return res.send("Successfully Verified");
                }else{
                    // Access Denied
                    return res.status(401).send(error);
                }
            } catch (error) {
                // Access Denied
                return res.status(401).send(error);
            }
        });


10. Elastic search (AWS)
    - https://medium.com/@moeghifar/running-up-elasticsearch-on-amazon-web-service-aws-with-nodejs-97300a8f24a4
    - https://www.javatpoint.com/advantages-and-disadvantages-of-elasticsearch#:~:text=Advantages%20of%20Elasticsearch&text=It%20is%20a%20real%2Dtime,for%20creating%20full%20backups%20easily.

    * Elasticsearch is a distributed restful search and analytical engine which built on top of Apache Lucene.

11. What is and Diff between .fork() and .spawn() methods?
    - https://www.geeksforgeeks.org/difference-between-spawn-and-fork-methods-in-node-js/

    * Both are ways to create child processes in Node.js in order to handle increasing workloads.

    * Spawn
        const { spawn } = require('child_process');
    * spawn takes the following syntax:- 
        spawn("comand to run","array of arguments",optionsObject)
    
    * Fork
    fork takes the following syntax:- 
        fork("path to module","array of arguments","optionsObject")



12. What is Indexing? (PostgreSQL)
    - https://medium.com/geekculture/indexing-in-postgres-db-4cf502ce1b4e
    - https://www.tutorialspoint.com/postgresql/postgresql_indexes.htm
    
    * It database server to find and retrieve specific rows 
    * Indexing makes columns faster to query --> by creating pointers to where data is stored within a database.

    * Need to find a piece of information in a large database --->  query would take a long time to run
    * Index has the names stored in alphabetical order.  table has the data stored ordered by an incrementing id based 
    * Types of Indexing
       - Clustered
       - Non-clustered
    
    * Clustered Indexes
        - uses the primary key to organize the data that is within the table. 
        - clustered index ensures that the primary key is stored in increasing order
        - The clustered index will be automatically created when the primary key is defined:
       
        - CREATE TABLE friends (id INT PRIMARY KEY, name VARCHAR, city VARCHAR);
        - However, in order to search for the --> “name” or “city” in the table, we would have to look at every entry because these columns do not have an index. This is where non-clustered indexes become very useful.
    
    * Non-Clustered Indexes
        - Non-clustered indexes are sorted references for a specific field, from the main table
        - Partial Indexes --> CREATE INDEX articles_flagged_created_at_index ON articles(created_at) WHERE flagged IS TRUE;
        - Viewing Indexes --> CREATE INDEX friends_city_desc ON friends(city DESC);

    * When to use Indexes
        - Indexes are meant to speed up the performance of a database, so use indexing whenever it significantly improves the performance of your database. As your database becomes larger and larger, the more likely you are to see benefits from indexing.

    * When not to use Indexes
      - data is written to the database, the original table (the clustered index) is updated first and then all of the indexes off of that table are updated.
      - If the database is constantly receiving writes then the indexes will never be usable.

13. Which one is better Indexing or Caching() (PostgreSQL)

    * When the Google crawler visits your site, it takes a snapshot of every page. It’s called the site’s cached version. But the crawler uses caching for the purpose of indexing. After the crawler has taken your page’s copy, it breaks it down to map varied search results to various web pages. This broken-down data is called Google’s index. There is less work involved in caching a page as compared to indexing. A page will not be cashed till it’s been indexed. So, caching is faster.

14. MongoDB vs PostgreSQL then which one is best?

    - https://www.openlogic.com/blog/postgresql-vs-mongodb

    * PostgreSQL vs. MongoDB Performance
        - MongoDB best for data warehousing and data analysis workloads 
        - MongoDB performs well with online applications that have very large data stores where data is required to be kept for years.

    * PostgreSQL vs. MongoDB Scalability
        -  Scaling is inherently built into MongoDB, , but with PostgreSQL an extension is required to add that capability.
        -  Scalability is the ability of a database to constantly adjust its resources to meet application demands.  MongoDB has a full range of vertical, horizontal, and elastic scaling options available, 
        - Vertical scaling (or scale-up) is the action of increasing the processing power and capacity of a single server (or VM, or instance) by adding more CPU, RAM, or disk space.
        - Horizontal scaling (or scale-out) involves dividing your application data and workload over multiple servers and adding servers to increase capacity. Each machine handles a subset of the overall workload, giving you unlimited scalability. 
        - MongoDB natively supports horizontal scaling through a method called sharding,

    *  If scaling is a chief requirement, then a database like MongoDB is a good option. If you need more consistent data, PostgreSQL will be worth considering.
    
15. What is a callback in node js?

    https://www.tutorialspoint.com/nodejs/nodejs_callbacks_concept.htm

        var fs = require("fs");
        var data = fs.readFileSync('input.txt');

        console.log(data.toString());
        console.log("Program Ended");

        => callback 
        => fs.readFile('input.txt', function (err, data) {
                if (err) return console.error(err);
                console.log(data.toString());
            });

16. Is it possible to achieve multithreading in nodejs? 
    - https://stackoverflow.com/questions/40028377/is-it-possible-to-achieve-multithreading-in-nodejs
    - https://medium.com/@mohllal/node-js-multithreading-a5cd74958a67

    * Node.js runs JavaScript code in a single thread, which means that your code can only do one task at a time. 
    --> However, Node.js itself is multithreaded and provides hidden threads through the libuv library, which handles I/O operations like reading files from a disk or network requests. T

    * While Node.js itself is multithreaded -- I/O and other such operations run from a thread pool -- JavaScript code executed by Node.js runs, for all practical purposes, in a single thread. This isn't a limitation of Node.js itself, but of the V8 JavaScript engine and of JavaScript implementations generally.

17. MVC
    - https://ryan-m-schleck.medium.com/mvc-patterns-in-express-c7efa25a7c86

    * Model — Is what data the app contains. It defines the shape of what our objects look like and the form this data should take.
    * View — This sets up how our data should be displayed and presented to the user. An HTML page would be a view hence in most MVC frameworks these are contained within a ‘views’ folder.
    * Controller — Is the logic that will update either the model or view in response to user input.


18. xlsx - SheetJS
    - https://docs.sheetjs.com/docs/solutions/processing
    - https://www.npmjs.com/package/xlsx

19. blocking-and-non-blocking-in-node-js
    https://www.geeksforgeeks.org/blocking-and-non-blocking-in-node-js/
    * Blocking: It refers to the blocking of further operation until the current operation finishes. Blocking methods are executed synchronously. Synchronously means that the program is executed line by line. The program waits until the called function or the operation returns.

20. what is single thread in node js why-node-js-is-a-single-threaded-language?

    https://www.geeksforgeeks.org/why-node-js-is-a-single-threaded-language/

    *     Node. js runs JavaScript code in a single thread, which means that your code can only do one task at a time. However, Node. js itself is multithreaded and provides hidden threads through the libuv library, which handles I/O operations like reading files from a disk or network requests.

    *  node follows the Single-Threaded with Event Loop Model. 
    * Advantages of Single-Threaded Event Loop over Multi-Threaded Request/Response Stateless Model:
    - Can handle more & more concurrent client’s requests with ease.
    - Eliminates the need of creating more and more threads, because of the Event loop.
    - Applications built on top of node.js use the least threads possible to reduce memory or resource usage.



21. How to send email with Nodemailer using Gmail account in Node.js ?
    - https://edigleyssonsilva.medium.com/how-to-send-emails-securely-using-gmail-and-nodejs-eef757525324
    - https://www.geeksforgeeks.org/how-to-send-email-with-nodemailer-using-gmail-account-in-node-js/
    Create an App Password for Gmail --> https://devanswers.co/create-application-specific-password-gmail/
    app password --> https://myaccount.google.com/apppasswords?pli=1&rapt=AEjHL4M4W9S0lelZrUNnaEsfLy0MZ5OQhTZwmkesGLKuw6TREuibwxBkdLy4uH2QjGBV0mubaOZXQTj0Gg5vf5ov22Q5y8gPXQ

22. file uploading-in-node-js
    https://www.geeksforgeeks.org/file-uploading-in-node-js/

   
23. cors error  
 https://abbasimusab2000.medium.com/cors-error-in-react-js-5de2cfc1a3bf
 
24. sequelize
    - https://www.npmjs.com/package/sequelize
    
    - Sequelize is an easy-to-use and promise-based Node.js ORM tool for Postgres, MySQL, MariaDB, SQLite, DB2, Microsoft SQL Server, and Snowflake. It features solid transaction support, relations, eager and lazy loading, read replication and more.

25. cluster 
    ex - https://blog.appsignal.com/2021/02/03/improving-node-application-performance-with-clustering.html
    - https://nodejs.org/api/cluster.html

    * optimize Node performance
    For examle 
        1- http://localhost:3002/api/1 --> request time is less
        2- http://localhost:3002/api/500000000000 --> request time is more


        a cluster refers to a group of interconnected computers that work together to perform a specific task or provide a service. Clusters are often used to improve performance, scalability, and reliability by distributing the workload across multiple machines.
    
    * Run with normal code If call r-2 and then call r1 in another tab r1 also takes time to give responce.
    * Run fork code If call r-2 and then call r1 in another tab r1 it doesnt take more time to give responce (Based on no of cpu's ex 6--> hit 6 tabs in the url small values give quick response and Big values take usual time.).


    * An instance of Node.js runs in a single thread which means that on a multi-core system (which most computers are these days), 
        not all cores will be utilized by the app. 
    * To take advantage of the other available cores, --> you can launch a cluster of Node.js processes and distribute the load between them.


    * In fact, the clustered app performed a bit worse compared to the one that doesn't use clusters. How come?
    * if your app isn't running a lot of CPU-intensive tasks, then it might not be worth the overhead to spawn up so many workers.
    * CPU-intensive --> tasks a lot of effort
    *  Clustering shines when it comes to CPU-intensive tasks. --> When your app is likely to run such tasks, then clustering will offer an advantage in terms of the number of such tasks it can run at a time.

    No code require for cluster, 
    * npm install pm2 -g
    * -> $ pm2 stop app.js

26. Single thread vs child process vs worker threads vs cluster in nodejs

    - https://alvinlal.netlify.app/blog/single-thread-vs-child-process-vs-worker-threads-vs-cluster-in-nodejs#thesolution
    * node only uses a single core of your CPU no matter how many cores you have.
    * child processes - mainly three methods
        - child_process.spawn()
        - child_process.fork()
        - child_process.exec()

    * const { fork, spawn } = require("child_process")
    * const { Worker } = require("worker_threads")
      const { workerData, parentPort } = require("worker_threads")
    * const cluster = require("cluster")

27. Event queue
    - https://stackoverflow.com/questions/33511910/where-is-the-node-js-event-queue
    
    * The event queue is built into the operating environment that hosts the Javascript interpreter. It isn't fundamental to Javascript itself so it's not part of the actual JS runtime.

28. Event-driven programming
    - https://www.geeksforgeeks.org/explain-event-driven-programming-in-node-js/

    * Once we start a Node.js server, it initializes the variables and functions and then listens for the occurrence of an event.
    * Event-driven programming is used to synchronize the occurrence of multiple events and to make the program as simple as possible. The basic components of an Event-Driven Program are:
     - A callback function ( called an event handler) is called when an event is triggered.
     - An event loop that listens for event triggers and calls the corresponding event handler for that event.

    *     // Import the 'events' module
        const events = require('events');
        const eventEmitter = new events.EventEmitter();

        // Handler associated with the event
        const connectHandler = function connected() {
            console.log('Connection established.');
        
            // Trigger the corresponding event
            eventEmitter.emit('data_received');
        }
        
        // Binds the event with handler
        eventEmitter.on('connection', connectHandler);
        
        // Binds the data received
        eventEmitter.on(
            'data_received', function () {
                console.log('Data Transfer Successful.');
            });
        
        // Trigger the connection event
        eventEmitter.emit('connection');
        
        console.log("Finish");

29. Asynchronous programming
    - https://www.geeksforgeeks.org/how-to-write-asynchronous-function-for-node-js/

    - The asynchronous function can be written in Node.js using ‘async’ preceding the function name.  

    * asynchronous function returns implicit Promise as a result. The async function helps to write promise-based code asynchronously via the event-loop.

    * Async functions will always return a value. Await function can be used inside the asynchronous function to wait for the promise. This forces the code to wait until the promise returns a result.

30. callback hell
    - https://www.geeksforgeeks.org/what-is-callback-hell-in-node-js/

    * This is a big issue caused by coding with complex nested callbacks. 
    * Here, each and every callback takes an argument that is a result of the previous callbacks.
    * he code structure looks like a pyramid, --> making it difficult to read and maintain. 
    * Also, if there is an error in one function, then all other functions get affected.

    * How to escape from a callback hell?
        - This is done by event queue and promises.
        - A promise is a returned object from any asynchronous function, to which callback methods can be added based on the previous function’s result.
        - Promises use .then() method to call async callbacks. We can chain as many callbacks as we want and the order is also strictly maintained.
        - Promises use .fetch() method to fetch an object from the network. It also uses .catch() method to catch any exception when any block fails.
        - So these promises are put ---> in event queue so that they don’t block subsequent JS code. 
        - other helpful keywords and methods like async, wait, settimeout() to simplify and make better use of callbacks.

31. Promises
    - https://www.geeksforgeeks.org/promises-in-node-js/

    * A promise is basically an advancement of callbacks in Node. 
    * To fix “Callback Hell” issue.
    * Promises notify whether the request is fulfilled or rejected. 
    *  .then() can be chained together, therefore every Promise is easy to identify in the code. The .catch(err) is executed if error(s) occurs. 

32. Middlewares (middleware in express.js ) and types of express middleware with example
    - https://www.geeksforgeeks.org/middleware-in-express-js/
    - https://expressjs.com/en/guide/writing-middleware.html
    - https://selvaganesh93.medium.com/how-node-js-middleware-works-d8e02a936113

    - Node.js is an open-source and cross-platform runtime environment built on Chrome’s V8 JavaScript engine for executing JavaScript code outside of a browser.
    -  NodeJS isn’t a framework, and it’s not a programming language

    * Express.js is a routing and Middleware framework for handling the different routing of the webpage and it works between the request and response cycle. 
    *  Middleware gets executed --> after the server receives the request and ---> before the controller actions send the response.
    * Middleware has the access to the request object, responses object, and next, it can process the request before the server send a response.
    * Middleware  for building applications more effectively and efficiently. The middleware will act as a connection between data, applications, and the users. When you are an organization with a multi-cloud environment, then middleware will make it more cost-effective for the development and running of the application at scale.
    * Middleware Syntax: The basic syntax for the middleware functions are as follows, 
        - app.get(path, (req, res, next) => {}, (req, res) => {})
        - The middle part (req,res,next)=>{} is the middleware function. 
        - Middleware functions take 3 arguments: 
            * the request object, 
            * the response object, and 
            * the next function in the application’s request-response cycle, 
            i.e., two objects and one function.
    * Advantages of using middleware:
        - Middleware can process request objects multiple times before the server works for that request.
        - Middleware can be used to add logging and authentication functionality.
        - Middleware improves client-side rendering performance.
        - Middleware is used for setting some specific HTTP headers.
        - Middleware helps for Optimization and better performance.

    # Types of express middleware 
       * Application level middleware app.use
       * Router level middleware router.use
        * Built-in middleware express.static,express.json,express.urlencoded
        * Error handling middleware app.use(err,req,res,next)
        * Thirdparty middleware bodyparser,cookieparser


33. Security optimizations
    - https://www.simform.com/blog/nodejs-security/

    * Top Node.js security risks
        1. Code injection
        2. Cross-site request forgery (CSRF) attack
        3. Default cookie names  
        4. X-Powered-By header
        5. Brute-force attacks
        6. Distributed Denial of Service (DDoS) attacks
        7. Cross-Site Scripting (XSS) attack

    * Best practices for improving Node.js security
        Application security
        1. Keep an eye on logging and monitoring to avoid irregularities
        2. Make use of flat Promise chains to avoid layers of nesting
        3. Avoid blocking the event loop for neat performance
        4. Managing uncaught exception to avoid security loopholes
        5. Make strong authentication policies
            - Execute “multi-factor authentication” or “two-factor authentication” on your application login to get rid of weak passwords.
        6. Remove unnecessary routes
        Data security
        7. Handle errors to prevent unauthorized attacks
        8. Send only necessary information to avoid data leakage
        Server security
        9. Limit request size to avoid DOS attacks
        10. Set up Cookie flags for session management
        11. Validate user inputs for restricting the XSS attacks
        12. Ensuring secure deserialization to prevent CSRF attacks
        13. Execute access control on each request
        14. Use appropriate security headers
        Platform security
        15. Make sure that packages are up to date
        16. Avoid using dangerous functions to maintain application stability
        17. Use security linters and SAST for methodological testing
        18. Make fluid build pipelines to strengthen system security
        19. Run Node.js as a non-root user
        20. Use strict mode


34. Performance optimizations
    - https://www.freecodecamp.org/news/how-to-optimize-nodejs-apis/
        1. Always Use Asynchronous Functions
        2. Avoid Sessions and Cookies in APIs, and Send Only Data in the API Response.
        3. Optimize Database Queries
        4. Optimize APIs with PM2 Clustering
        5. Reduce TTFB (Time to First Byte)
        6. Use Error Scripts with Logging
        7. Use HTTP/2 Instead of HTTP
        8. Run Tasks in Parallel
            - Use async.js to help you run tasks. Parallelizing tasks has a great impact on the performance of your API. It reduces latency and minimizes blocking operations.

        9. Use Redis to Cache the App
            - Redis is the advanced version of Memcached. It optimizes the APIs response time by storing and retrieving the data from the main memory of the server. It increases the performance of the database queries which also reduces access latency.

35. Payment gateway integration (stripe) in node

    * Steps to Integrate Stripe Payments in Node.js App
        1. Create Stripe Account
        2. Get Tokens
        3. Setting up the Node.js Server 
            - cors: You’ll require cors middleware because you will be making requests to the Stripe server. 
            - express: You’ll use express to create the backend server. 
            - stripe: The stripe npm dependency will help you access the Stripe API from your server. 
            - dotenv: This dependency will help you manage your environment variables and store your secret keys. 
            - nodemon: This dependency automatically restarts the Node.js application when file changes are detected in the directory. 
        4. Create the Server  --> server in the index.js file. 
        5. Code Setup - Create React App 
        6. Setting Up the Frontend  
        7. Test Card Details
            * Test cards let you simulate several scenarios: 
            - Successful payments by card brand or country 
            - Card errors due to declines, fraud, or invalid data 
            - Disputes and refunds 
            - Authentication with 3D Secure and PINs 

38. Did mongoDB collection ever has primary and foreign key relation? and mongodb-embedded-documents and model-embedded-one-to-many-relationships-
    - https://www.geeksforgeeks.org/mongodb-embedded-documents/
    - https://www.mongodb.com/docs/manual/tutorial/model-embedded-one-to-many-relationships-between-documents/

    - No. MongoDB doesn't support primary key-foreign key relationship.

    - MongoDB has _id key field for every document that uniquely identifies the particular document.

    * The primary key-foreign key relationship can be achieved by embedding one document inside the another. As an example, a department document can have its employee document(s) embedded.
        - In MongoDB, you can only nest document up to 100 levels.
        - The overall document size must not exceed 16 MB.


39. Given simple chat app scenario to design DB schema?

    * user
        - first_name, last_name, id, created date
    * message
        - message table would be --> id, subject, message_body, create_date and expiry_date, creator_id
    * message_recipient
        - recipient_id
        - table is to hold the mapping between messages and their recipients.
        - When a message is sent to one recipient, one record will be inserted into this table with the recipient’s id in the recipient_id column.
    * group 

40. index file in Prisma
    - https://blog.logrocket.com/how-configure-indexes-prisma/

    model Post {
        id        Int      @id @default(autoincrement())
        createdAt DateTime @default(now())
        updatedAt DateTime @updatedAt
        title     String
        content   String?
        published Boolean  @default(false)
        viewCount Int      @default(0)
        author    User?    @relation(fields: [authorId], references: [id])
        authorId  Int?

        @@index([title, content])
     }
    * The index has been added in the last line with the @@index([title, content]) attribute and its respective arguments, the title and content columns.

    * Configuring indexes in NoSQL databases

        -   @@fulltext([title(sort: "Asc"), content])
            @@index([title, banner.url], map: "title_banner_url_idx")
        -   two indexes for the Post model: 
        - one a multiple-column fulltext index made up with the title and content columns, with the title column sorted in ascending order. 
        - The second index is another multiple-column index made up with the title post model column and the url field of the Banner composite type.

41. indexes in Database schema
    - https://www.geeksforgeeks.org/indexing-in-databases-set-1/

    * Indexing is a way to optimize the performance of a database by minimizing the number of disk accesses required when a query is processed. 
    * It is a data structure technique which is used to quickly locate and access the data in a database. 

42. html-into-pdf-with-node-js-and-puppeteer
    - https://www.bannerbear.com/blog/how-to-convert-html-into-pdf-with-node-js-and-puppeteer/

43. async and await
    - https://www.geeksforgeeks.org/using-async-await-in-node-js/

44. Difference between async and promises? Which one is best?
    - https://www.geeksforgeeks.org/difference-between-promise-and-async-await-in-node-js/

    * async and await results in more concise and easier to reason about code
    * Async and await allows you to wrap your code using a try and catch to handle errors. This can make it easier to manage errors compared to promise rejected chaining and catch()

    * Promise 
        - Promise has 3 states – resolved, rejected and pending.
        - Error handling is done using .then() and .catch() methods.
        - Promise chains can become difficult to understand sometimes.
    
    * async await
        - It does not have any states. It returns a promise either resolved or rejected. 
        - Error handling is done using .try() and .catch() methods.

45. AWS Lamda

    * AWS Lambda allows you to add custom logic to AWS resources such as Amazon S3 buckets and Amazon DynamoDB tables, so you can easily apply compute to data as it enters or moves through the cloud. It is easy to get started with AWS Lambda.

46. HTTP vs HTTPS explain what exactly happen ?
    * HTTPS
        - SSL certificate
        - The use of HTTPS protocol is mainly required where we need to enter the bank account details.
        - used fot the login credentials. 

    * Http:
        - The page loading speed is fast.

47. How nodejs architecture works?
    - https://www.geeksforgeeks.org/node-js-web-application-architecture/
    - https://www.simplilearn.com/understanding-node-js-architecture-article#GoTop

    * Node.js is a JavaScript-based platform that is mainly used to create I/O-intensive web applications
    * Node.js Server Architecture: 
        - To manage several concurrent clients, Node.js employs a “Single Threaded Event Loop” design. The JavaScript event-based model and the JavaScript callback mechanism are employed in the Node.js Processing Model.
        - It employs two fundamental concepts:  --> Asynchronous model --> Non-blocking of I/O operations
        - These features enhance the scalability, performance, and throughout of Node.js web applications.
    * Components of the Node.js Architecture:
        - Requests => the requests to the server can be either blocking (complex) or non-blocking (simple).
        - Node.js Server => The Node.js server accepts user requests, processes them, and returns results to the users.
        - Event Queue => The main use of Event Queue is to store the incoming client requests and pass them sequentially to the Event Loop.
        - Thread Pool => The Thread pool in a Node.js server contains the threads that are available for performing operations required to process requests.
        - Event Loop => Event Loop receives requests from the Event Queue and sends out the responses to the clients.
        - External Resources => In order to handle blocking client requests, external resources are used. They can be of any type ( computation, storage, etc).

    * Workflow of Nodejs Server:
        - Users send requests (blocking or non-blocking) to the server for performing operations.
        - The requests enter the Event Queue first at the server-side.
        - Event Loop processes the non-blocking requests which do not require external resources and returns the responses to the corresponding clients
        - For blocking requests, a single thread is assigned to the process for completing the task by using external resources.
        - After the completion of the operation, the request is redirected to the Event Loop which delivers the response back to the client.

    * Advantages:
        - The Node.js server can efficiently handle a high number of requests by employing the use of Event Queue and Thread Pool.
        - There is no need to establish multiple threads because Event Loop processes all requests one at a time, therefore a single thread is sufficient.
        - The entire process of serving requests to a Node.js server consumes less memory and server resources since the requests are handled one at a time.

48. Node.js ORM(Object Relational Mapping)
    - https://medium.com/tkssharma/learn-all-about-different-orm-in-node-js-2021-38536828c1f0
    - https://blog.logrocket.com/node-js-orms-why-shouldnt-use/

    * Advantages of Using ORM
        - optimized SQL queries, thereby eliminating the hassle for developers
        - make code easier to update, maintain, and reuse
        - ORMs will shield your application from SQL injection attacks 
        - ORMs provide the concept of Database Abstraction which makes ---> switching databases easier and creates a consistent code base for your application.
    
    # Prisma        
       *   Prisma, you define your models in the declarative Prisma schema which serves as the single source of truth for your database schema and the models in your programming language.
       * Prisma is a next-generation ORM that consists of these tools:
            - Prisma Client: Auto-generated and type-safe query builder for Node.js & TypeScript
            - Prisma Migrate: Declarative data modeling & migration system
            - Prisma Studio: GUI to view and edit data in your database

49. How will you do one to many and many to one mapping in Node.js?
    - https://www.bezkoder.com/mongoose-one-to-many-relationship/

50. What is indexing in MongoDB?
    - https://www.mongodb.com/docs/manual/indexes/#:~:text=The%20index%20stores%20the%20value,the%20ordering%20in%20the%20index.

    - db.collection.createIndex( <key and index type specification>, <options>).
    - db.NAME_OF_COLLECTION.dropIndex({KEY:1}) 
    - db.NAME_OF_COLLECTION.getIndexes() 
    * Indexes support the efficient execution of queries in MongoDB. 
    * Without indexes, MongoDB must perform a collection scan, i.e. scan every document in a collection, to select those documents that match the query statement. MongoDB can use the index to limit the number of documents it must inspect.
    *  The index stores the => value of a specific field or set of fields, ordered by the value of the field. The ordering of the index entries supports efficient equality matches and range-based query operations. In addition, MongoDB can return sorted results by using the ordering in the index.
    * Default _id Index
        - MongoDB creates a unique index on the _id field during the creation of a collection. The _id index prevents clients from inserting two documents with the same value for the _id field. 
        -  You cannot drop this index on the _id field.


51. How will you make the API secure?
    - https://crashtest-security.com/api-security-best-practices/#:~:text=Use%20HTTPS%2FTLS%20for%20REST,protect%20authentication%20credentials%20in%20transit. 
    Securing APIs with Best Practices for API Security
    - https://www.f5.com/labs/learning-center/securing-apis-10-best-practices-for-keeping-your-data-and-infrastructure-safe

    * Use throttling and rate-limiting
    * Scan for API Vulnerabilities
    * Use HTTPS/TLS for REST APIs => offer a secured protocol to transfer encrypted data between web browsers and servers. Apart from other forms of information, HTTPS also helps to protect authentication credentials in transit. 
    * Restrict HTTP Methods to Secure APIs
    * Implement sufficient input validation
    * API Security By Using an API Gateway

53. How do we do joints in MongoDB?
    - https://www.w3schools.com/nodejs/nodejs_mongodb_join.asp#:~:text=Join%20Collections,which%20fields%20that%20should%20match.
    - https://hevodata.com/learn/mongodb-joins/

    * {
        $lookup:
            {
            from: <collection to join>,
            localField: <field from the input documents>,
            foreignField: <field from the documents of the "from" collection>,
            as: <output array field>
            }
        }
    ==> db.classes.aggregate( [
        {
            $lookup:
                {
                    from: "members",
                    localField: "enrollmentlist",
                    foreignField: "name",
                    as: "enrollee_info"
                }
        }
        ] )
    * MongoDB is not a relational database, but you can perform a left outer join by using the $lookup stage.
    * The $lookup stage lets you specify which collection you want to join with the current collection, and which fields that should match.
    * One of the major differences between SQL and NoSQL Databases is when it comes to the JOIN clause.
    * MongoDB Lookup Aggregation
    * MongoDB Joins are performed by Lookup. It performs a Left Outer Join to two or more Collections. But Lookup is only permitted in Aggregate operations.

54. What is query param?
    - https://www.geeksforgeeks.org/reading-query-parameters-in-node-js/

    * The query parameter is the variable whose value is passed in the URL in the form of key-value pair at the end of the URL after a question mark (?).
    *  For example, www.geeksforgeeks.org?name=abc&age=12 where, ---> ‘name’ is the key of query parameter whose value is ‘abc’.
    => 
    --<app.get("/user", function(req, res){
        var name = req.query.name
        var age = req.query.age
        console.log("Name :", name)
        console.log("Age :", age)
    })
}

55. How will you add loadbalancer?
    - https://medium.com/techintoo/load-balancing-node-js-51b854fb4f4f

56. Prisma ORM 
    - https://www.prisma.io/docs/concepts/overview/what-is-prisma

57. Write code for DB connection.
    - https://help.scalegrid.io/docs/postgresql-connecting-to-nodejs-driver
    # mongo db with mongoose
        require("dotenv").config();
        const mongoose = require("mongoose");
        // dbURI = mongodb://localhost:27017/MERN

        module.exports = () => {
            const connection = mongoose
                .connect(process.env.dbURI)
                .then((result) => console.log("Connected to database"))
                .catch((err) => console.log("could not connect to database"));
        };
    
    # pgsql
        const { Client } = require('pg')

        const client = new Client({
            user: 'sgpostgres',
            host: 'SG-PostgreNoSSL-14-pgsql-master.devservers.scalegrid.io',
            database: 'postgres',
            password: 'password',
            port: 5432,
        })
        client.connect(function(err) {
            if (err) throw err;
            console.log("Connected!");
        });

    # mongo db with mongodb
        var MongoClient = require('mongodb').MongoClient;
        var url = "mongodb://localhost:27017/mydb";

        MongoClient.connect(url, function(err, db) {
            if (err) throw err;
            console.log("Database created!");
            db.close();
        });

58. How will you find second largest number in table using query?

    * SELECT MAX (column_name) 
        FROM table_name 
        WHERE column_name NOT IN (SELECT Max (column_name) 
                                FROM table_name); 

59. MongoDB interview questions and answers

    - https://www.javatpoint.com/mongodb-interview-questions
    - https://www.interviewbit.com/mongodb-interview-questions/

    * Create Collection using mongosh
        - db.createCollection("posts")
        - db.posts.insertOne(object)
    * Insert Documents 
        - insertOne, insertMany  
        - db.books.insertOne({"title" : "Start With Why"}) --> insert a single document
        -  insertMany --> insert a many documents (array of objects)
    * Find Data
        - find, findOne()
        - find() --> If left empty, all documents will be returned.
            - db.posts.find( {category: "News"} )
            - db.posts.find({}, {title: 1, date: 1}) -->  2nd parameter is optional. If omitted, all fields will be included in the results.
            - db.posts.find({}, {_id: 0, title: 1, date: 1}) 
            - Note: You cannot use both 0 and 1 in the same object. The only exception is the _id field. You should either specify the fields you would like to include or the fields you would like to exclude.

    * Update Document
        - updateOne, updateMany
        - db.posts.updateOne( { title: "Post Title 1" }, { $set: { likes: 2 } } )  --> set method update that document
        -  updateOne and updateMany each takes a filter document as their first parameter and a modifier document, which describes changes to make, as the second parameter.
        - upsert --> db.posts.updateOne( 
                { title: "Post Title 5" }, 
                {
                    $set: 
                    {
                        title: "Post Title 5",
                        body: "Body of post.",
                        category: "Event",
                        likes: 5,
                        tags: ["news", "events"],
                        date: Date()
                    }
                }, 
                { upsert: true }
            ) --> insert the document if it is not found
        - db.posts.updateMany({}, { $inc: { likes: 1 } }) --> Update likes on all documents by 1. For this we will use the $inc (increment) operator:
    * replaceOne 
        - replaceOne also takes a filter as the first parameter, but as the second parameter replaceOne expects a document with which it will replace the document matching the filter.
    * Delete Documents
        - deleteOne and deleteMany 
        - db.posts.deleteOne({ title: "Post Title 5" })
        - db.posts.deleteMany({ category: "Technology" })

    * Aggregation Pipelines
        - Aggregation operations allow you to group, sort, perform calculations, analyze data, and much more.

60. MongoDB: An introduction
    - https://www.geeksforgeeks.org/mongodb-an-introduction/

    * most popular NoSQL database,  is an open-source document-oriented database.
    * ‘NoSQL’ means ‘non-relational’
    * SQL databases store data in tabular format. -->  data is stored in a predefined data model --> not very much flexible for today’s real-world highly growing applications.
    * (RDBMS) is not the correct choice when it comes to handling big data by the virtue of their design since they are not horizontally scalable.
    * NoSQL databases are more scalable and provide superior performance. 

    * MongoDB -->  scales by adding more and more servers, increases productivity --> flexible document model. --> There is no concept of schema or relationship.
    * MongoDB is faster as compared to RDBMS due to efficient indexing and storage techniques.
    * Features of MongoDB:
     - Document Oriented
     - Indexing
     - Scalability
     - Replication and High Availability
     - Aggregation

    * Where do we use MongoDB?

        MongoDB is preferred over RDBMS in the following scenarios:

        - Big Data: -->If you have huge amount of data to be stored in tables, think of MongoDB before RDBMS databases. MongoDB has built-in solution for partitioning and sharding your database.
        
        - Unstable Schema: --> Adding a new column in RDBMS is hard whereas MongoDB is schema-less. Adding a new field does not effect old documents and will be very easy.
        
        - Distributed data --> Since multiple copies of data are stored across different servers, recovery of data is instant and safe even if there is a hardware failure

61. postgresql: An introduction
    - https://www.geeksforgeeks.org/what-is-postgresql-introduction/

    *   object-relational database management system and is open-source. 
    * it is highly stable, very low effort is required to maintain this DBMS.

    * Why PostgreSQL is best for you?
        The key features that make PostgreSQL a reliable and user-friendly are listed below:
        - User-defined types
        - Table inheritance
        - Sophisticated locking mechanism
        - Foreign key referential integrity
        - Views, rules, subquery
        - Nested transactions (savepoints)
        - Multi-version concurrency control (MVCC) feature was first implemented by PostgreSQL.
        - Asynchronous replication
        - Native Microsoft Windows Server version
        - Tablespaces
        - Point-in-time recovery

62. simple node js server initialization

    var http = require('http');

    var server = http.createServer(function(req,res){
        res.writeHead(200, {'Content-Type': 'text/plain'});
        res.write('Hello World!');
        res.end();
    })

server.listen(5000);
console.log('Node.js web server at port 5000 is running..')


# other

* Nodejs frameworks you can use

ExpressJS
NestJS
MeteorJS
Socket.io
Koajs
Sails

* databases you can use

PostgresSQL
MySQL
mongoDB
redis

* Typescript

* Testing with Jest
Testing is really important all around the development and it is really important to make your tests available for the projects you build. It will provide you more comfort in the long run and basic unit tests will help you understand the code much more clearly.


* +Bonus GraphQL
Graphql is a very powerful tool and it makes queries and requests much easier. After learning API structures with nodejs i suggest you to learn graphql afterwards.

fn vs class comp
simple function component
HOF
Redux flow
Reducer
Redux-thunk
component to component relate
simple example with map and filter

callback hell
Are worked on the micro services
Are worked on the serverless architecture
Are worked on the cloud related
how handle the large file uploads

