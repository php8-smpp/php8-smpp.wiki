# SMPP Client Library (v0.1)  

Lightweight PHP implementation of SMPP protocol (v3.4) for SMS gateways.  

**Key Features**:  
- Support for Transmitter/Receiver/Transceiver modes  
- Configurable reading strategies (blocking/non-blocking/hybrid)  
- PDU parsing and generation  

**Quick Start**:  
```php
$client = ClientBuilder::createForSockets(['smpp.example.com:2775'])
    ->setCredentials('login', 'pass')
    ->buildClient();
```

[Getting Started](#) | [API Reference](#) | [Troubleshooting](#)