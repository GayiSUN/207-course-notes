# UML ↔ Java questions

## Question 1 · UML to Java

`Account` is abstract and declares the shared balance and withdrawal operation.
Both account types extend it. Only `SavingsAccount` implements
`InterestBearing`. The implementation bodies are omitted as allowed by the
exercise. The placeholder returns keep the declarations compilable.

```java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        // Implementation omitted.
    }

    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private double overdraftLimit;

    public ChequingAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        return false; // Placeholder.
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private double rate;

    public SavingsAccount(double balance) {
        super(balance);
    }

    @Override
    public boolean withdraw(double amount) {
        return false; // Placeholder.
    }

    @Override
    public void addInterest() {
        // Implementation omitted.
    }
}
```

The two subclass constructors call `super(balance)` because `Account` declares
a constructor that takes the balance.

## Question 2 · Java to UML

[Completed vehicle class diagram](vehicles-uml-starter.puml)

The two solid, hollow-triangle arrows represent `Car extends Vehicle` and
`ElectricCar extends Car`. The dashed, hollow-triangle arrow represents
`ElectricCar implements Chargeable`. The diagram marks `Vehicle` and its
`maxSpeed()` method as abstract, `make` as protected, and `batteryLevel` as private.
