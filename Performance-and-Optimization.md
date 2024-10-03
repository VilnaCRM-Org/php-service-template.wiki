Welcome to the **Performance and Optimization** GitHub page, which is dedicated to showcasing our comprehensive approach to enhancing the efficiency and speed of our PHP Service Template application. Our goal is to share insights, methodologies, and results from rigorous testing and optimization processes to help developers achieve peak performance in their own applications.

## Testing Environment

To ensure our PHP Service Template is optimized for high performance, we conducted extensive testing using standardized infrastructure on AWS. This approach allows us to identify bottlenecks, optimize code, and achieve significant performance improvements. By utilizing AWS for our testing environment, we ensure consistency and uniformity across all tests, enabling developers to work with the same setup and achieve comparable results. This unified testing framework provides a reliable foundation for evaluating performance, regardless of geographic location or hardware variations, ensuring all team members can collaborate effectively on optimization efforts. Below are the details of the hardware and software components used in our testing environment:

### Server Specifications:
- **Instance Type:** t2.micro
- **CPU:** 1 core
- **Memory:** 1 GB RAM
- **Storage:** 30 GB

### Software Specifications:
- **Operating System:** Ubuntu 24.04 LTS
- **PHP Service Template Version:** 1.3.1
- **PHP Version:** 8.3
- **Symfony Version:** 7.4
- **Database:** PostgreSQL 16
- **Load Testing Tools:** Grafana K6

## Running Load Tests in AWS

For detailed steps on how to configure and run AWS load tests, refer to the [Testing Documentation](https://github.com/VilnaCRM-Org/php-service-template/wiki/Testing-Documentation#steps-for-running-aws-load-tests) on our GitHub Wiki. Below is a quick summary and some additional context to help you get started:

### Steps Summary:
1. **AWS CLI Configuration**: Ensure that your AWS CLI is configured with the proper credentials and region settings. Follow the [AWS CLI setup guide](https://docs.aws.amazon.com/cli/v1/userguide/cli-chap-configure.html).
2. **Provision AWS Resources**: Run `make aws-load-tests` to automatically provision an EC2 instance, configure the necessary IAM roles, and create an S3 bucket for results storage.
3. **Run Load Tests**: Execute predefined load tests by customizing environment variables for your project needs. You can configure the AWS region, instance type, and other parameters using CLI environment variables such as `REGION`, `AMI_ID`, `INSTANCE_TYPE`, etc.
4. **Review Results**: After the tests, the results will be automatically saved to an S3 bucket for analysis.
![image](https://github.com/user-attachments/assets/8539fe48-8b08-4a88-a955-7fe5f8262892)

### Cleanup:
Once the tests are done, run `make aws-load-tests-cleanup` to automatically terminate the EC2 instance and clean up all related AWS resources.

## Benchmarks 

Here you will find the results of load tests for each PHP Service Template endpoint, with a graph, that shows how execution parameters were changing over time for different load scenarios. Also, the metric for Smoke testing will be provided, alongside a table, that will show the most important of them.

Each endpoint was tested for smoke load scenarios. You can learn more about them [here](https://grafana.com/docs/k6/latest/testing-guides/test-types/). 

The most important metrics for each test, which you'll find in tables include:
- **Target rps:** This number specifies the max requests per second rate, that will be reached during the test.
- **Real rps:** This number specifies the average requests per second rate, that was reached during a testing scenario.
- **Virtual users:**  The number of simulated users accessing the service simultaneously. This helps in understanding how the application performs under different levels of user concurrency.
- **Rise duration:** The time period over which the load is gradually increased from zero to the desired number of requests per second or virtual users. This helps to observe how the system scales with increasing load.
- **Plateau duration:**  The time period over which the load is holding the peak load. This helps to monitor the system's ability to handle the constant load gracefully.
- **Fall duration:** The time period over which the load is gradually decreased back to zero from the peak load. This helps to monitor the system's ability to gracefully handle the reduction in load and ensure there are no residual issues.
- **P(99):** This number specifies the time, which it took for 99% of requests to receive a successful response. 

### REST API
- [Get Health](#Get-Health-Test)

### Get User Test

| Target RPS | Real RPS  | Virtual Users | Rise Duration  | Fall Duration  | P(99) |                        
|------------|-----------|---------------|----------------|----------------|------ |
|    20      |    9      |      10       |       10s      |     10s        |  6s   |

![image](https://github.com/user-attachments/assets/dfb244c2-ba4d-4c62-9907-c6545c3351bb)
![image](https://github.com/user-attachments/assets/d1697fca-7a81-4b24-8987-acd9bdec7e3c)


[Go back to navigation](#REST-API)

Learn more about [[Testing Documentation|Testing-Documentation]].
  