# Strategy Pattern

## Purpose
1. Define a family of algorithms and make them interchangeable

## Common Uses
- Payment processing
- Authentication strategies

## Examples
### Payment Credit or Paypal
```csharp
public interface IPaymentStrategy
{
    void Pay(decimal amount);
}

public class CreditCardPayment : IPaymentStrategy
{
    public void Pay(decimal amount) => Console.WriteLine($"Paid {amount} via Credit Card");
}

public class PayPalPayment : IPaymentStrategy
{
    public void Pay(decimal amount) => Console.WriteLine($"Paid {amount} via PayPal");
}

```

## Usage
```csharp
IPaymentStrategy payment = new PayPalPayment();
payment.Pay(100);
```