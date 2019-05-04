* IntelliJ which can also be called an intelligent version of the eclipse can be availed for **free** in https://www.jetbrains.com/idea/download/#section=windows under university account login.

* To make the Docker up and running Hyper-V should be enabled in windows.

* Steps:
1. Open IntelliJ and start Docker.
2. The working java executable file for the container is built by: mvn clean package -U -DskipTests
3. Creating individual images for worker and frontier:  
   * docker build -t squirrel.worker -f Dockerfile.worker .
   * docker build -t squirrel.frontier -f Dockerfile.frontier .
4. Finally to compose docker image: docker-compose -f docker-compose.yml up 
5. The grep command is used to search text or searches the given file for lines containing a match to the given strings or 
   words. By default, grep displays the matching lines. Use grep to search for lines of text that match one or many 
   regular expressions, and outputs only the matching lines. For Windows users, instead of grep one can use findstr which 
   does a similar operation. Below are few of the commands:
    * docker-compose logs | grep error (Linux or Mac users)
    * docker-compose logs | findstr error (Windows users)
    * docker-compose logs worker3 | grep info (Linux/Mac users) (gives logs for the worker3 (for eg) which are of type info)
    * docker-compose logs worker3 | findstr info (Windows users)
    * docker-compose logs -f worker1 | findstr error (For looking into the active logs by using the -f option)
6. Solution for debugging the errors:
    * Firstly, copy the docker logs to a file namely, filename.log using the below command: (Note: the parameter -f is for 
      live log monitoring. 
      * docker-compose logs -f | grep -in error >> logs/mylog.log
    * Secondly, eliminate the errors which are already reported by using them as a string by the below command.
      * grep -Evi “string_1|string_2|string3...” mylog.log

To start each container seperately, use the following commands
   * docker build -f Dockerfile.frontier -t squirrel.frontier -t dicegroup/squirrel-frontier .
   * docker build -f Dockerfile.worker -t squirrel.worker -t dicegroup/squirrel-worker .
   * docker build -f Dockerfile.mockup -t squirrel.mockup .
   * docker build -f Dockerfile.web -t squirrel.web .