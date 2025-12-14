# AWS SNS FIFO → SQS FIFO → Lambda

##  Project Overview
This project demonstrates a decoupled messaging architecture using AWS SNS FIFO, SQS FIFO, and AWS Lambda.

A Lambda Function URL is used to accept user input through a simple message box (HTTP request).
When the user submits a message:

-  Lambda publishes the message to an SNS FIFO Topic

- SNS delivers the message to an SQS FIFO Queue

- The message is safely stored in SQS for further processing
## AWS Services Used

1. AWS Lambda – Accepts user messages via Function URL

2. SNS FIFO Topic – Publishes ordered messages

3. SQS FIFO Queue – Receives messages from SNS

4. IAM Role – Allows Lambda to publish messages to SNS

## Steps
### Step 1 :-Create one SNS topic(fifo)
![](./Img/Screenshot%20(152).png)
### Step 2 :- Create one SQS queue
![](./Img/Screenshot%20(153).png)
### Step 3 :- Subscribe your SNS topic inside SQS queue
![](./Img/Screenshot%20(154).png)
### Step 4 :- Create one lambda function
![](./Img/Screenshot%20(155).png)
### Step 5 :- Write code inside lambda function
- To send user messages to an SNS FIFO topic when the Lambda Function URL is called.
1. Write SNS topic arn in the code 
2. Deploy the code and create function url

![](./Img/Screenshot%20(156).png)
### Step 6 :- Give the SNS full access permission to Lambda
Go to permissions and click on role

![](./Img/Screenshot%20(157).png)

![](./Img/Screenshot%20(158).png)

### Step 7 :- Open Lambda Function URL in browser
#### 1. Enter a message

![](./Img/Screenshot%20(160).png)
#### 2. Click on submit
- Message is sent to SNS FIFO
- SNS forwards message to SQS FIFO

![](./Img/Screenshot%20(161).png)

### Step 8 :- Go to your SQS queue and click on send & receive message
![](./Img/Screenshot%20(162).png)
#### 1. Click on poll for message

![](./Img/Screenshot%20(163).png)
#### 2.Verify message

![](./Img/Screenshot%20(164).png)

### Conclusion

This project successfully demonstrates a decoupled, reliable, and ordered messaging system using AWS Lambda, SNS FIFO, and SQS FIFO.


