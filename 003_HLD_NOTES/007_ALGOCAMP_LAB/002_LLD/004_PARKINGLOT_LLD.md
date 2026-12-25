# Parking lot LLD · Java 21

## Table of contents

- [Requirements](#requirements) · [Business flow](#business-flow) · [Class relationships](#class-relationships)
- [Project setup](#project-setup)
- [01 Floors and slots](#01-floors-and-slots)
- [02 Nearest compatible slot](#02-nearest-compatible-slot)
- [03 Ticket and pricing](#03-ticket-and-pricing)
- [04 Active tickets and searches](#04-active-tickets-and-searches)
- [05 Entry and exit](#05-entry-and-exit)
- [06 Main](#06-main) · [End-to-end trace](#end-to-end-trace)
- [Concurrency and recovery](#concurrency-and-recovery) · [Interview revision](#interview-revision)

## Requirements

A driver arrives in a white car, receives a ticket for the nearest compatible slot, pays at exit and leaves. The next driver can reuse that slot.

| Operation | Business rule |
|---|---|
| Entry | Capture registration, colour and type. Issue one active ticket per registration. |
| Allocation | Choose the lowest floor number, then the lowest free compatible slot number. |
| Lookup | Locate by registration or vehicle. Find active registrations and locations by colour. |
| Exit | Look up the ticket, calculate the charge and pay by cash, card or FASTag. |
| Failure | Reject duplicate entry and full capacity. Keep the vehicle parked on a declined payment. |
| Reuse | Remove the active ticket and free the slot only after successful payment. |

**Scope** · This is the multi-floor exercise in [Parkinglot.pdf](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/requirements/Parkinglot.pdf). The separate Gojek command parser is outside this walkthrough. The console represents the gate. Payment strategies simulate payment. No web server or database is required.

**Decisions for this example** · The entry is on floor 1. Each floor numbers its slots from 1. Location means floor plus slot. Use the repository’s compatibility rules, including dedicated electric spaces. A started hour costs 40 units for cars or 20 for bikes, including electric variants. Zero elapsed time costs zero. An optional flat charge is added once.

## Business flow

```mermaid
flowchart TD
    A[Driver arrives] --> B{Already parked?}
    B -->|Yes| R[Reject entry]
    B -->|No| C[Find nearest compatible space]
    C -->|None| R
    C -->|Found| D[Occupy slot and issue ticket]
    D --> E[Present ticket at exit]
    E --> F[Calculate fee]
    F --> G{Payment accepted?}
    G -->|No| H[Keep ticket and slot]
    H -->|Retry| E
    G -->|Yes| I[Close ticket and free slot]
```

### Picture the lot before coding

| Floor | Slot 1 | Slot 2 | Slot 3 |
|---|---|---|---|
| 1 · entry | Bike | Car | Electric car |
| 2 | Car | Electric bike | — |

A car skips F1-S1 and takes **F1-S2**. A second car takes **F2-S1**. F1-S3 stays available for an electric vehicle.

## Class relationships

```mermaid
classDiagram
    ParkingLot "1" *-- "1..*" ParkingFloor
    ParkingFloor "1" *-- "1..*" ParkingSlot
    ParkingSlot "0..1" --> "0..1" Vehicle : currently holds
    Ticket "0..*" --> "1" Vehicle : issued for
    Ticket "0..*" --> "1" ParkingSlot : records
    Ticket "1" --> "0..*" PricingStrategy : sums
    Ticket --> "0..1" PaymentStrategy : pays with
```

A slot can have many tickets **over time**. Only one can be active at a time. The ticket already points to its slot, so a separate vehicle-to-slot map would duplicate that information.

## Project setup

[Original repository](https://github.com/singhsanket143/Parking-lot-problem-LLD) · [Pinned revision](https://github.com/singhsanket143/Parking-lot-problem-LLD/tree/b4a3f440c69bc3788d1fa850ab011f2c89afd946) · [Original class diagram](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/requirements/Parkinglot.pdf)

Use the original classes as your starting point. Run these commands in Windows Command Prompt in a folder without spaces.

```cmd
git clone https://github.com/singhsanket143/Parking-lot-problem-LLD.git ParkingLotStudy
cd ParkingLotStudy
git switch -c parking-study b4a3f440c69bc3788d1fa850ab011f2c89afd946
mkdir out
javac -version
```

Open ParkingLotStudy in IntelliJ. Select JDK 21 and mark **src** as Sources Root. Keep the existing package names. Each linked class opens its exact original source. Leave files unchanged unless a step says **Create**, **Replace** or **Edit**.

### Changes to the supplied project

| Original file | What to notice | Fix |
|---|---|---|
| [ParkingFloor](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ParkingFloor.java) | Registration always returns false | Store the slot once |
| [ParkingSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ParkingSlot.java) | Optional field starts as null | Start empty and guard occupancy |
| [LinearSearchFindingStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/LinearSearchFindingStrategy.java) | List order determines the result | Compare floor and slot numbers |
| [PricingService](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/services/PricingService.java) | A loop variable is reassigned, then the old list is summed | Sum the actual computed charges |
| [ParkingLotService](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/services/ParkingLotService.java) | Frees first, skips payment selection and leaves the ticket in a map | Use one active-ticket store and pay first |
| [Main](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/Main.java) | Starter console output | Run one complete visit |

### Test first at each step

Use **one** scratch file, `src/Check.java`. Replace its contents at each red step. Run these two commands before and after the implementation. A missing method or class counts as the first red result. Only run Java when compilation succeeds.

```cmd
dir /s /b src\*.java > sources.txt
javac -d out @sources.txt && java -ea -cp out Check
```

The `-ea` flag enables Java assertions. Green means the last line says PASS. Every check uses a fresh in-memory lot. No JUnit or build plugin is needed.

## 01 Floors and slots

Read the original classes from left to right. An electric vehicle can also charge. Slot compatibility is specified by the concrete slot constructors.

```mermaid
classDiagram
    Vehicle <|-- Car
    Vehicle <|-- Bike
    Vehicle <|-- ElectricCar
    Vehicle <|-- ElectricBike
    ElectricVehicle <|.. ElectricCar
    ElectricVehicle <|.. ElectricBike
```

| Build order | Original classes |
|---|---|
| 1 · Identity | [VehicleType](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/VehicleType.java) → [Vehicle](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/Vehicle.java) → [ElectricVehicle](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/ElectricVehicle.java) |
| 2 · Vehicles | [Car](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/Car.java) · [Bike](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/Bike.java) · [ElectricCar](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/ElectricCar.java) · [ElectricBike](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/mobility/ElectricBike.java) |
| 3 · Slot contracts | [ParkingSlotStatus](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ParkingSlotStatus.java) · [CarSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/CarSlot.java) · [BikeSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/BikeSlot.java) · [ElectricSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ElectricSlot.java) |
| 4 · Ownership | [ParkingFloor](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ParkingFloor.java) ↔ [ParkingSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ParkingSlot.java) |
| 5 · Concrete slots | [CarParkingSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/CarParkingSlot.java) · [BikeParkingSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/BikeParkingSlot.java) · [ElectricCarParkingSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ElectricCarParkingSlot.java) · [ElectricBikeParkingSlot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ElectricBikeParkingSlot.java) |

```mermaid
classDiagram
    ParkingFloor "1" *-- "0..*" ParkingSlot
    ParkingSlot <|-- CarParkingSlot
    ParkingSlot <|-- BikeParkingSlot
    ParkingSlot <|-- ElectricCarParkingSlot
    ParkingSlot <|-- ElectricBikeParkingSlot
```

| Vehicle | Bike | Car | Electric bike | Electric car |
|---|---|---|---|---|
| Bike | Yes | Yes | — | — |
| Car | — | Yes | — | — |
| Electric bike | — | — | Yes | Yes |
| Electric car | — | — | — | Yes |

Read across a row to see which **slot types** accept that vehicle. Constructing a slot already calls the floor’s registration method. Do not manually add it a second time.

### Red · A newly constructed slot should appear on its floor

```java
import java.util.*;
import models.mobility.*;
import models.parking.*;
import models.payments.*;
import models.pricing.*;
import models.tickets.Ticket;
import services.*;

public class Check {
    public static void main(String[] args) {
        ParkingFloor floor = new ParkingFloor(1, new ArrayList<>());
        Car car = new Car("B-01", "White");
        ParkingSlot slot = new CarParkingSlot(1, floor);
        assert floor.getParkingSlots().size() == 1;
        assert slot.getVehicle().isEmpty();
        slot.setVehicle(car);
        assert !slot.isSlotAvailable();
        slot.removeVehicle();
        assert slot.isSlotAvailable();
        System.out.println("PASS");
    }
}
```

### Green · Implementation

**Edit `src/models/parking/ParkingFloor.java`** · Replace the entire addParkingSlot method.

```java
public boolean addParkingSlot(ParkingSlot slot) {
    if (slot.getFloor() != this || slot.getSlotNumber() < 1) {
        throw new IllegalArgumentException("Invalid slot location");
    }
    for (ParkingSlot existing : parkingSlots) {
        if (existing.getSlotNumber() == slot.getSlotNumber()) {
            throw new IllegalArgumentException("Duplicate slot number");
        }
    }
    return parkingSlots.add(slot);
}
```

**Edit `src/models/parking/ParkingSlot.java`** · Replace the vehicle field declaration.

```java
private Optional<Vehicle> vehicle = Optional.empty();
```

**Edit `src/models/parking/ParkingSlot.java`** · Replace the entire setVehicle method.

```java
public void setVehicle(Vehicle candidate) {
    if (!isSlotAvailable() || !isVehicleSupported(candidate)) {
        throw new IllegalStateException("Slot unavailable for this vehicle");
    }
    vehicle = Optional.of(candidate);
    status = ParkingSlotStatus.OCCUPIED;
}
```

**Run Check again** · The constructor registers one empty slot. Parking and releasing restore its initial state.

## 02 Nearest compatible slot

**Strategy** · [ParkingLot](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/ParkingLot.java) holds floors. [FindSlotStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/parking/FindSlotStrategy.java) defines selection. [FindSlotStrategyFactory](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/factories/FindSlotStrategyFactory.java) creates the search strategy. Keep those three files.

```mermaid
flowchart LR
    A[All floors] --> B[All slots]
    B --> C[Free and compatible]
    C --> D[Minimum floor then slot]
    D --> E[Optional result]
```

### Red · Build slot 3 before slot 1 to expose list-order selection

```java
import java.util.*;
import models.mobility.*;
import models.parking.*;
import models.payments.*;
import models.pricing.*;
import models.tickets.Ticket;
import services.*;

public class Check {
    public static void main(String[] args) {
        ParkingFloor floor = new ParkingFloor(1, new ArrayList<>());
        Car car = new Car("B-01", "White");
        new CarParkingSlot(3, floor);
        new BikeParkingSlot(2, floor);
        new CarParkingSlot(1, floor);
        ParkingLot lot = new ParkingLot(List.of(floor), List.of());
        FindSlotStrategy search = new LinearSearchFindingStrategy();
        ParkingSlot first = search.findSlot(lot, car).orElseThrow();
        assert first.getSlotNumber() == 1;
        first.setVehicle(car);
        assert search.findSlot(lot, new Car("B-02", "Blue")).orElseThrow().getSlotNumber() == 3;
        System.out.println("PASS");
    }
}
```

### Green · Implementation

**Replace `src/models/parking/LinearSearchFindingStrategy.java`**

```java
package models.parking;

import java.util.Comparator;
import java.util.Optional;
import models.mobility.Vehicle;

public class LinearSearchFindingStrategy implements FindSlotStrategy {
    @Override
    public Optional<ParkingSlot> findSlot(ParkingLot lot, Vehicle vehicle) {
        Comparator<ParkingSlot> nearest = Comparator
                .comparingInt((ParkingSlot s) -> s.getFloor().getFloorNumber())
                .thenComparingInt(ParkingSlot::getSlotNumber);

        return lot.getFloors().stream()
                .flatMap(floor -> floor.getParkingSlots().stream())
                .filter(ParkingSlot::isSlotAvailable)
                .filter(slot -> slot.isVehicleSupported(vehicle))
                .min(nearest);
    }
}
```

**Run Check again** · The result is slot 1, then slot 3. Slot 2 is closer but incompatible. The scan visits each slot once.

## 03 Ticket and pricing

```mermaid
classDiagram
    Ticket --> "1" ParkingSlot
    Ticket --> "1" Vehicle
    Ticket --> "0..*" PricingStrategy
    PricingStrategy <|.. HourlyPricingStrategy
    PricingStrategy <|.. ConstantPricingStrategy
    Ticket ..> PricingService : requests total
    PricingService ..> PricingStrategyFactory : builds hourly charge
```

Keep [PricingStrategyType](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/pricing/PricingStrategyType.java), [PricingStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/pricing/PricingStrategy.java), [ConstantPricingStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/pricing/ConstantPricingStrategy.java) and [HourlyPricingStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/pricing/HourlyPricingStrategy.java). The lot stores a pricing template. Each ticket needs its **own** elapsed hours. Never change a shared strategy while calculating one driver’s fee.

| Entry | Exit | Started hours | Hourly rate | Flat fee | Total |
|---|---|---:|---:|---:|---:|
| 09:00 | 10:01 | 2 | 40 | 0 | 80 |
| 09:00 | 10:00 | 1 | 20 | 5 | 25 |

### Red · A 61-minute car visit must cost 80

```java
import java.util.*;
import models.mobility.*;
import models.parking.*;
import models.payments.*;
import models.pricing.*;
import models.tickets.Ticket;
import services.*;

public class Check {
    public static void main(String[] args) {
        ParkingFloor floor = new ParkingFloor(1, new ArrayList<>());
        Car car = new Car("B-01", "White");
        Ticket t = new Ticket(0L, car, new CarParkingSlot(1, floor),
                List.of(new HourlyPricingStrategy(40, 0)));
        t.setExitTime(61L * 60_000);
        assert PricingService.calculateParkingCharge(t) == 80;
        Ticket bike = new Ticket(0L, new Bike("X", "Blue"), new BikeParkingSlot(2, floor),
                List.of(new HourlyPricingStrategy(40, 0), new ConstantPricingStrategy(5)));
        bike.setExitTime(3_600_000L);
        assert PricingService.calculateParkingCharge(bike) == 25;
        System.out.println("PASS");
    }
}
```

### Green · Implementation

Use the original [ServerConfig](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/config/ServerConfig.java) rate for cars. Replace the floor division in [TimeHelpers](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/helpers/TimeHelpers.java) with ceiling division.

**Replace `src/helpers/TimeHelpers.java`**

```java
package helpers;

public class TimeHelpers {
    public static long convertMillisecondsToHours(long elapsed) {
        if (elapsed < 0) throw new IllegalArgumentException("Exit before entry");
        return Math.ceilDiv(elapsed, 3_600_000L);
    }
}
```

**Replace `src/factories/PricingStrategyFactory.java`**

```java
package factories;

import config.ServerConfig;
import helpers.TimeHelpers;
import models.pricing.*;
import models.tickets.Ticket;

public class PricingStrategyFactory {
    public static PricingStrategy createHourlyPricingStrategy(Ticket ticket) {
        int rate = switch (ticket.getVehicle().getType()) {
            case BIKE, ELECTRIC_BIKE -> 20;
            case CAR, ELECTRIC_CAR -> ServerConfig.PRICE_PER_HOUR;
        };
        long elapsed = ticket.getExitTime().orElseThrow() - ticket.getEntryTime();
        return new HourlyPricingStrategy(rate, TimeHelpers.convertMillisecondsToHours(elapsed));
    }
}
```

**Replace `src/services/PricingService.java`**

```java
package services;

import factories.PricingStrategyFactory;
import models.pricing.*;
import models.tickets.Ticket;

public class PricingService {
    public static long calculateParkingCharge(Ticket ticket) {
        long total = 0;
        for (PricingStrategy template : ticket.getPricingStrategies()) {
            PricingStrategy charge = template.getType() == PricingStrategyType.HOURLY
                    ? PricingStrategyFactory.createHourlyPricingStrategy(ticket)
                    : template;
            total += charge.calculatePrice();
        }
        return total;
    }
}
```

**Run Check again** · The ticket total uses the newly created hourly charge, including any flat fee. The factory supplies the actual rate and duration.

## 04 Active tickets and searches

**Repository** · Keep the original [Ticket](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/tickets/Ticket.java) fields. Expose its generated ID and initialize both optional fields. A LinkedHashMap keyed by registration holds the open tickets in entry order.

```mermaid
classDiagram
    ParkingLotService "1" --> "1" ActiveTickets
    ActiveTickets "1" --> "0..*" Ticket : open visits
    Ticket --> "1" Vehicle : registration and colour
    Ticket --> "1" ParkingSlot : location
```

### Red · The first compile fails because ActiveTickets and getId are missing

```java
import java.util.*;
import models.mobility.*;
import models.parking.*;
import models.payments.*;
import models.pricing.*;
import models.tickets.Ticket;
import services.*;

public class Check {
    public static void main(String[] args) {
        ParkingFloor floor = new ParkingFloor(1, new ArrayList<>());
        Car car = new Car("B-01", "White");
        ActiveTickets active = new ActiveTickets();
        Ticket ticket = new Ticket(0L, car, new CarParkingSlot(1, floor), List.of());
        active.add(ticket);
        assert active.byId(ticket.getId()) == ticket;
        assert active.locationOf("B-01").equals("F1-S1");
        assert active.registrationsByColor("white").equals(List.of("B-01"));
        assert active.locationsByColor("White").equals(List.of("F1-S1"));
        active.remove(ticket);
        assert active.registrationsByColor("White").isEmpty();
        System.out.println("PASS");
    }
}
```

### Green · Implementation

**Edit `src/models/tickets/Ticket.java`** · Replace the exitTime declaration.

```java
private Optional<Long> exitTime = Optional.empty();
```

**Edit `src/models/tickets/Ticket.java`** · Replace the paymentStrategy declaration.

```java
private Optional<PaymentStrategy> paymentStrategy = Optional.empty();
```

**Edit `src/models/tickets/Ticket.java`** · Insert this method above getEntryTime().

```java
public String getId() { return id; }
```

**Create `src/services/ActiveTickets.java`**

```java
package services;

import java.util.*;
import models.parking.ParkingSlot;
import models.tickets.Ticket;

public class ActiveTickets {
    private final Map<String, Ticket> tickets = new LinkedHashMap<>();

    public boolean contains(String plate) {
        return tickets.containsKey(plate);
    }

    public void add(Ticket ticket) {
        String plate = ticket.getVehicle().getRegistrationNumber();
        if (tickets.putIfAbsent(plate, ticket) != null) {
            throw new IllegalStateException("Already parked");
        }
    }

    public Ticket byId(String id) {
        return tickets.values().stream()
                .filter(t -> t.getId().equals(id))
                .findFirst().orElseThrow(() -> new NoSuchElementException("Inactive ticket"));
    }

    private String location(Ticket ticket) {
        ParkingSlot slot = ticket.getParkingSlot();
        return "F" + slot.getFloor().getFloorNumber() + "-S" + slot.getSlotNumber();
    }

    public String locationOf(String plate) {
        Ticket ticket = tickets.get(plate);
        if (ticket == null) throw new NoSuchElementException("Vehicle not parked");
        return location(ticket);
    }

    private List<Ticket> byColor(String color) {
        return tickets.values().stream()
                .filter(t -> color.equalsIgnoreCase(t.getVehicle().getColor())).toList();
    }

    public List<String> registrationsByColor(String color) {
        return byColor(color).stream().map(t -> t.getVehicle().getRegistrationNumber()).toList();
    }

    public List<String> locationsByColor(String color) {
        return byColor(color).stream().map(this::location).toList();
    }

    public void remove(Ticket ticket) {
        tickets.remove(ticket.getVehicle().getRegistrationNumber(), ticket);
    }
}
```

**Run Check again** · Vehicle and location queries now share one source of active tickets. Registration lookup averages O(1). ID and colour searches scan O(n).

## 05 Entry and exit

**Service API** · One service owns one lot. It locks entry and exit on that service instance. Keep the existing [PaymentStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/payments/PaymentStrategy.java), [CashPaymentStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/payments/CashPaymentStrategy.java), [CardPaymentStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/payments/CardPaymentStrategy.java) and [FastagPaymentStrategy](https://github.com/singhsanket143/Parking-lot-problem-LLD/blob/b4a3f440c69bc3788d1fa850ab011f2c89afd946/src/models/payments/FastagPaymentStrategy.java).

```mermaid
sequenceDiagram
    participant Gate
    participant Service
    participant ActiveTickets
    participant Payment
    Gate->>Service: parkCar(vehicle, time)
    Service->>Service: Select and occupy
    Service->>ActiveTickets: Add ticket
    Service-->>Gate: Ticket
    Gate->>Service: leaveParking(id, time, payment)
    Service->>ActiveTickets: Find open ticket
    Service->>Payment: Pay calculated fee
    alt Declined
        Payment-->>Service: Exception
        Service-->>Gate: Still parked
    else Accepted
        Payment-->>Service: Return normally
        Service->>Service: Release slot
        Service->>ActiveTickets: Remove ticket
        Service-->>Gate: Amount paid
    end
```

### Red · The old service returns void and cannot accept a payment or timestamp

```java
import java.util.*;
import models.mobility.*;
import models.parking.*;
import models.payments.*;
import models.pricing.*;
import models.tickets.Ticket;
import services.*;

public class Check {
    public static void main(String[] args) {
        ParkingFloor floor = new ParkingFloor(1, new ArrayList<>());
        Car car = new Car("B-01", "White");
        ParkingSlot slot = new CarParkingSlot(1, floor);
        ParkingLot lot = new ParkingLot(List.of(floor), List.of(new HourlyPricingStrategy(40, 0)));
        ParkingLotService gate = new ParkingLotService(lot, new LinearSearchFindingStrategy());
        Ticket t = gate.parkCar(car, 0L);
        try {
            gate.parkCar(car, 1L);
            throw new AssertionError("Duplicate accepted");
        } catch (IllegalStateException expected) {
            assert expected.getMessage().equals("Already parked");
        }
        try {
            gate.parkCar(new Car("B-02", "Red"), 2L);
            throw new AssertionError("Full lot accepted another car");
        } catch (IllegalStateException expected) {
            assert expected.getMessage().equals("No compatible slot");
        }
        try {
            gate.leaveParking(t.getId(), 60_000L, fee -> { throw new IllegalStateException("Declined"); });
            throw new AssertionError("Decline ignored");
        } catch (IllegalStateException expected) {
            assert expected.getMessage().equals("Declined");
        }
        assert !slot.isSlotAvailable() && t.getExitTime().isEmpty();
        long paid = gate.leaveParking(t.getId(), 60_000L, new CashPaymentStrategy());
        assert paid == 40 && slot.isSlotAvailable();
        assert gate.locationsByColor("White").isEmpty();
        Ticket next = gate.parkCar(new Car("B-02", "Red"), 70_000L);
        assert next.getParkingSlot() == slot;
        System.out.println("PASS");
    }
}
```

### Green · Implementation

Use service methods as the console API. The timestamp arguments make the examples repeatable. A declined payment throws before any exit is committed. A retry calculates the fee at the new attempt time.

**Edit `src/models/tickets/Ticket.java`** · Add this method before setExitTime(). It clears an unsuccessful checkout attempt.

```java
public void resetCheckout() {
    exitTime = Optional.empty();
    paymentStrategy = Optional.empty();
}
```

**Edit `src/models/tickets/Ticket.java`** · Replace the entire calculateAndPay method.

```java
public long calculateAndPay() {
    long amount = PricingService.calculateParkingCharge(this);
    paymentStrategy.orElseThrow().pay(amount);
    return amount;
}
```

**Replace `src/services/ParkingLotService.java`**

```java
package services;

import java.util.*;
import models.mobility.Vehicle;
import models.parking.*;
import models.payments.PaymentStrategy;
import models.tickets.Ticket;

public class ParkingLotService {
    private final ParkingLot lot;
    private final FindSlotStrategy finder;
    private final ActiveTickets active = new ActiveTickets();

    public ParkingLotService(ParkingLot lot, FindSlotStrategy finder) {
        this.lot = lot;
        this.finder = finder;
    }

    public synchronized Ticket parkCar(Vehicle vehicle, long now) {
        String plate = vehicle.getRegistrationNumber();
        if (active.contains(plate)) throw new IllegalStateException("Already parked");

        ParkingSlot slot = finder.findSlot(lot, vehicle)
                .orElseThrow(() -> new IllegalStateException("No compatible slot"));
        Ticket ticket = new Ticket(now, vehicle, slot, lot.getPricingStrategies());
        slot.setVehicle(vehicle);
        active.add(ticket);
        return ticket;
    }

    public synchronized long leaveParking(String id, long now, PaymentStrategy payment) {
        Ticket ticket = active.byId(id);
        if (now < ticket.getEntryTime()) throw new IllegalArgumentException("Invalid time");
        Objects.requireNonNull(payment);

        ticket.setExitTime(now);
        ticket.setPaymentStrategy(payment);
        long amount;
        try {
            amount = ticket.calculateAndPay();
        } catch (RuntimeException failure) {
            ticket.resetCheckout();
            throw failure;
        }

        ticket.getParkingSlot().removeVehicle();
        active.remove(ticket);
        return amount;
    }

    public synchronized String locationOf(String plate) {
        return active.locationOf(plate);
    }

    public synchronized String locationOf(Vehicle vehicle) {
        return active.locationOf(vehicle.getRegistrationNumber());
    }

    public synchronized List<String> registrationsByColor(String color) {
        return active.registrationsByColor(color);
    }

    public synchronized List<String> locationsByColor(String color) {
        return active.locationsByColor(color);
    }
}
```

**Run Check again** · A decline retains the ticket and slot. The successful retry releases both, allowing the next vehicle to reuse the space.

## 06 Main

**Acceptance criteria before coding** · Two white cars must occupy different floors. A 61-minute visit costs 80. The first car disappears from the colour search after exit. The next car gets its space.

The five checks are complete. Keep the final Check file for regression testing or remove it. Only Main is needed to run the application.

**Replace `src/Main.java`**

```java
import java.util.*;
import factories.FindSlotStrategyFactory;
import models.mobility.*;
import models.parking.*;
import models.payments.*;
import models.pricing.*;
import models.tickets.Ticket;
import services.ParkingLotService;

public class Main {
    public static void main(String[] args) {
        ParkingFloor f1 = new ParkingFloor(1, new ArrayList<>());
        ParkingFloor f2 = new ParkingFloor(2, new ArrayList<>());
        new BikeParkingSlot(1, f1);
        new CarParkingSlot(2, f1);
        new ElectricCarParkingSlot(3, f1);
        new CarParkingSlot(1, f2);
        new ElectricBikeParkingSlot(2, f2);

        ParkingLot lot = new ParkingLot(List.of(f1, f2),
                List.of(new HourlyPricingStrategy(40, 0)));
        ParkingLotService gate = new ParkingLotService(lot,
                FindSlotStrategyFactory.createLinearSearchFindSlotStrategy());

        long minute = 60_000L;
        Car first = new Car("B-01", "White");
        Ticket ticket = gate.parkCar(first, 0L);
        gate.parkCar(new Car("B-02", "White"), minute);
        gate.parkCar(new ElectricBike("E-03", "Blue"), 2 * minute);

        System.out.println("B-01 at " + gate.locationOf(first));
        System.out.println("B-02 at " + gate.locationOf("B-02"));
        System.out.println("E-03 at " + gate.locationOf("E-03"));
        System.out.println("White plates " + gate.registrationsByColor("White"));
        System.out.println("White slots " + gate.locationsByColor("White"));

        long paid = gate.leaveParking(ticket.getId(), 61 * minute, new CardPaymentStrategy());
        System.out.println("Fee " + paid);
        System.out.println("Still white " + gate.registrationsByColor("White"));

        gate.parkCar(new Car("B-04", "Red"), 62 * minute);
        System.out.println("B-04 at " + gate.locationOf("B-04"));
    }
}
```


## End-to-end trace

Run Main in IntelliJ or use the following commands from the project root.

```cmd
dir /s /b src\*.java > sources.txt
javac -d out @sources.txt && java -cp out Main
```

**Verified console output**

```text
B-01 at F1-S2
B-02 at F2-S1
E-03 at F1-S3
White plates [B-01, B-02]
White slots [F1-S2, F2-S1]
Paid using Card: 80.0
Fee 80
Still white [B-02]
B-04 at F1-S2
```

| Elapsed time | F1-S2 | F1-S3 | F2-S1 | Open tickets |
|---|---|---|---|---:|
| Start | Free | Free | Free | 0 |
| 0 min | B-01 | Free | Free | 1 |
| 1 min | B-01 | Free | B-02 | 2 |
| 2 min | B-01 | E-03 | B-02 | 3 |
| 61 min | Free | E-03 | B-02 | 2 |
| 62 min | B-04 | E-03 | B-02 | 3 |

**Why is E-03 on floor 1?** The repository allows electric bikes in electric car spaces. Floor priority wins over an exact type match on floor 2. A dedicated-bike-first policy would be a different FindSlotStrategy.

## Concurrency and recovery

### Two gates compete for one slot

```mermaid
sequenceDiagram
    participant A as Gate A
    participant DB as Shared database
    participant B as Gate B
    A->>DB: Claim F1-S2 if empty
    B->>DB: Claim F1-S2 if empty
    DB-->>A: One row updated
    DB-->>B: Zero rows updated
    B->>DB: Search again
```

| Scenario | Console implementation | Production change |
|---|---|---|
| Two entry gates | One synchronized service serializes calls | Claim the slot and insert the ticket in one transaction. Enforce unique active plate and slot. |
| Slow payment | Holds the service lock during simulated payment | Persist a pending attempt, release the lock, call the provider, then finalize. |
| Timeout after debit | A thrown exception is treated as a decline | Keep the slot occupied. Reconcile the original attempt before retrying with the same idempotency key. |
| Process crash | The map disappears on restart | Persist visits and payment results. Resume unfinished exits from durable state. |
| Large lot | O(slots) search and O(active tickets) ID lookup | Index available slots by type and location. Add an index on ticket ID. |

### Exit recovery model for a real deployment

```mermaid
stateDiagram-v2
    Parked --> Pending : request payment
    Pending --> Parked : confirmed decline
    Pending --> Unknown : timeout
    Unknown --> Parked : confirmed unpaid
    Unknown --> Paid : confirmed paid
    Pending --> Paid : payment accepted
    Paid --> Closed : release slot and close ticket
```

**Demo boundaries** · Use one service instance per lot and stable, nonblank registration numbers. Treat returned model objects as read-only. The original entities expose setters, so mutating a parked vehicle’s plate could invalidate the map. The original payment API accepts float. Use integer minor units end to end for real billing. The demo has no charging fee, payment gateway, durable history or hardware control.

## Interview revision

| Question | Short answer |
|---|---|
| Why Strategy? | Slot selection, fee rules and payment vary independently. |
| Why a factory? | A ticket supplies the duration and vehicle type needed to construct a fresh hourly calculator. |
| Why one active map? | The ticket links both the vehicle and its slot. One removal clears the active lookup. |
| Why test a declined payment? | A successful-only demo hides the release-before-payment bug. |
| Where does synchronization stop helping? | A second service instance or JVM owns a different lock. |

**Bug squash drill** · Move slot release above payment in a disposable copy. Run the step 5 check. Find the first failing assertion, inspect the slot and restore the correct order. Then run the same check again.
