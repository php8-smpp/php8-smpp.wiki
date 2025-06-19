## Transport Configuration  
```php
$config = new SocketTransportConfig();
$config->setReadStrategy(
    new RetryableReadDecorator(
        new NonBlockingReadStrategy(),
        maxRetries: 3,
        delayMs: 100
    )
);
```

**Parameters**:  
| Option          | Default | Description                     |  
|-----------------|---------|---------------------------------|  
| `maxRetries`    | 3       | Max retry attempts for reads    |  
| `delayMs`       | 100     | Delay between retries (ms)      |  
```