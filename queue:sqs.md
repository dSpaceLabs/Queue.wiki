AWS SQS Queue
=============

The `SqsQueue` allows you to use [AWS SQS](https://aws.amazon.com/sqs/). It supports both Standard and FIFO queues.

You MUST install the AWS PHP SDK in order to use this queue.

```bash
composer require aws/aws-sdk-php
```

## Usage

```php
<?php

use Aws\Credentials\Credentials;
use Aws\Sqs\SqsClient;
use Dspacelabs\Component\Queue\SqsQueue;

$credentials = new Credentials($accessKey, $secretKey);
$client = new SqsClient([
    'version'     => 'latest',
    'region'      => 'us-east-1',
    'credentials' => $credentials,
]);

/**
 * $client = The SqsClient from the AWS SDK
 * $queueUrl = The SQS Queue URL provided by AWS, just view the Queue details in AWS
 * $name = The name you want to give your queue. This should be unique within your App
 *         and is not related to anything AWS
 */
$queue = new SqsQueue($client, $queueUrl, $name);
```

## FIFO Queues

In order to use FIFO Queues you need to add some message attributes like this

```php
$message->addAttribute('MessageGroupId', $messageGroupId);
$message->addAttribute('MessageDeduplicationId', $messageDepulicationId);
$queue->publish($message);
```