# ATM with the State pattern · Build one transaction from scratch

## Table of contents

- [Requirements](#requirements)
- [01 State](#01-state)
- [02 ReadyForTransactionState](#02-readyfortransactionstate)
- [03 ReadCardDetailsAndPinState](#03-readcarddetailsandpinstate)
- [04 ReadingCashWithdrawlDetailsState](#04-readingcashwithdrawldetailsstate)
- [05 DispensingCashState](#05-dispensingcashstate)
- [06 EjectingCardState](#06-ejectingcardstate)
- [07 Full Main](#07-full-main)
- [08 Remaining types](#08-remaining-types)
- [Run and trace](#run-and-trace)

## Requirements

1. Start a withdrawal and obtain a transaction ID.
2. Read the card and PIN. Select the debit or credit manager.
3. Accept the amount and validate the withdrawal.
4. Check ATM cash, dispense it, eject the card and return to ready.
5. Allow cancellation during PIN or amount entry. Reject events called in the wrong state.

```mermaid
stateDiagram-v2
    [*] --> Ready
    Ready --> PIN : start
    PIN --> Amount : valid
    PIN --> Eject : invalid
    Amount --> Dispense : approved
    Amount --> Eject : rejected
    PIN --> Ready : cancel
    Amount --> Ready : cancel
    Dispense --> Eject : paid
    Eject --> Ready : take card
```

### Start with an empty project

1. In IntelliJ create an empty **Java** project with **JDK 21** and the IntelliJ build system. Leave sample code disabled.
2. Mark **src** as Sources Root. Under it create the package `ATMMachine_StateDesignPattern`. Add subpackages as you encounter them. Preserve the case of `DTO` and `Enums`.
3. Follow the numbered edits in order. **Create** adds one file. **Replace file** overwrites the entire file. **Replace method** changes just the named method, including its `@Override` annotation.
4. Build after any edit with **Ctrl+F9**. At each checkpoint run the latest **Main**. Compare the screen name with the output shown. The transaction ID will vary.

Every block is ready to copy at its step. You never need to refer ahead or uncomment a transition. The final project preserves the original Java files except for the ATM getter and the completed Main.

| Checkpoint | New behavior | Last screen printed |
|---|---|---|
| 1 | Load the interface and enum | Ready label only |
| 2 | Generate a transaction ID | Ready |
| 3 | Enter PIN and validate card | PIN |
| 4 | Submit amount and check approval | Amount |
| 5 | Simulate payout | Dispense |
| 6 | Eject card and reset | Ready |
| 7 | Trace the complete withdrawal | Ready |

Each checkpoint stops at the last state you have built. For example, checkpoint 3 validates the PIN. The transition to the amount screen is added in checkpoint 4.

## 01 State

**What can a customer do?** Begin with the event contract. The first action is starting a transaction. No ATM or concrete state is needed to declare that method.

### State · first event

Create this tiny interface first. Expand it once its parameter and return types exist.

**Edit 01 · Create**  
`src/ATMMachine_StateDesignPattern/state/State.java`

```java
package ATMMachine_StateDesignPattern.state;

public interface State {
    int initTransaction();
}
```

The full interface needs two more types. **ATMState** names the current screen. **Card** carries the card details and itself needs **CardType**.

```mermaid
classDiagram
    State ..> ATMState : returns
    State ..> Card : accepts
    Card "0..*" --> "1" CardType : type
```

### ATMState

Give each of the five screens a name.

**Edit 02 · Create**  
`src/ATMMachine_StateDesignPattern/Enums/ATMState.java`

```java
package ATMMachine_StateDesignPattern.Enums;

public enum ATMState {

    READY_FOR_TRANSACTION,
    READ_CARD_DETAILS_AND_PIN,
    DISPENSING_CASH,
    EJECTING_CARD,
    READING_CASH_WITHDRAW_DETAILS;
}
```

### CardType

A card uses one funding type. The factory will use it in step 3.

**Edit 03 · Create**  
`src/ATMMachine_StateDesignPattern/Enums/CardType.java`

```java
package ATMMachine_StateDesignPattern.Enums;

public enum CardType {

        DEBIT,
        CREDIT;
}
```

### Card

Build the object passed to the PIN, withdrawal and payout methods. Use dummy data since the original toString includes the PIN.

**Edit 04 · Create**  
`src/ATMMachine_StateDesignPattern/models/Card.java`

```java
package ATMMachine_StateDesignPattern.models;

import ATMMachine_StateDesignPattern.Enums.CardType;

public class Card {

    private final long cardNumber;

    private final int pin;

    private final String name;

    private final CardType cardType;

    private final String bankName;

    public Card(long cardNumber, int pin, String name, CardType cardType, String bankName) {
        this.cardNumber = cardNumber;
        this.pin = pin;
        this.name = name;
        this.cardType = cardType;
        this.bankName = bankName;
    }

    public String getBankName() {
        return bankName;
    }

    public long getCardNumber() {
        return cardNumber;
    }

    public int getPin() {
        return pin;
    }

    public String getName() {
        return name;
    }

    public CardType getCardType() {
        return cardType;
    }

    // toString
    @Override
    public String toString() {
        return "Card{" + "cardNumber=" + cardNumber + ", pin=" + pin + ", name=" + name + ", cardType=" + cardType + ", bankName=" + bankName + '}';
    }
}
```

### State · complete contract

Replace the starter interface with the complete original. A concrete state must implement all seven methods.

**Edit 05 · Replace file**  
`src/ATMMachine_StateDesignPattern/state/State.java`

```java
package ATMMachine_StateDesignPattern.state;

import ATMMachine_StateDesignPattern.Enums.ATMState;
import ATMMachine_StateDesignPattern.models.Card;

public interface State {

    int initTransaction();

    boolean readCardDetailsAndPin(Card card, String pin); // returns true if card is valid and false otherwise

    int dispenseCash(Card card, int amount, int transactionId); // returns the amount dispensed

    void ejectCard();

    boolean readCashWithdrawDetails(Card card, int transactionId, int amount); // returns true if cash withdrawl details are valid and false otherwise

    boolean cancelTransaction(int transactionId); // returns true if transaction is cancelled and false otherwise

    ATMState getState();
}
```

### Checkpoint 1 · Main

Confirm the contract and starting label compile. At this point no ATM has been created.

**Edit 06 · Create**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.state.State;
import ATMMachine_StateDesignPattern.Enums.ATMState;

public class Main {
    public static void main(String[] args) {
        System.out.println(State.class.getSimpleName());
        System.out.println(ATMState.READY_FOR_TRANSACTION);
    }
}
```

**Sample output**

```text
State
READY_FOR_TRANSACTION
```

## 02 ReadyForTransactionState

**Event** · `initTransaction()` needs a transaction ID. Build the three request types required by BackendAPI, then the backend, the ATM and its first handler. First build ATM with a State field. Once the Ready handler exists, connect it in the constructor.

```mermaid
classDiagram
    ATM "1" --> "1" State : current
    State <|.. ReadyForTransactionState
    ReadyForTransactionState --> "1" ATM : changes
    ReadyForTransactionState --> "1" BackendAPI : starts transaction
    ATM --> "1" BackendAPI : updates state
    BackendAPI <|.. NodeBackendAPI
```

### CreateTransactionRequestDTO

Send the ATM ID to open a transaction.

**Edit 07 · Create**  
`src/ATMMachine_StateDesignPattern/DTO/CreateTransactionRequestDTO.java`

```java
package ATMMachine_StateDesignPattern.DTO;

public class CreateTransactionRequestDTO {

        private final String atmId;

        public CreateTransactionRequestDTO(String atmId) {
            this.atmId = atmId;
        }

        public String getAtmId() {
            return atmId;
        }

}
```

### UpdateATMStateRequestDTO

Send the machine ID and new screen whenever the ATM changes state.

**Edit 08 · Create**  
`src/ATMMachine_StateDesignPattern/DTO/UpdateATMStateRequestDTO.java`

```java
package ATMMachine_StateDesignPattern.DTO;

import ATMMachine_StateDesignPattern.Enums.ATMState;

public class UpdateATMStateRequestDTO {

    private final String atmId;
    private final ATMState state;

    public UpdateATMStateRequestDTO(String atmId, ATMState state) {
        this.atmId = atmId;
        this.state = state;
    }

    public String getAtmId() {
        return atmId;
    }

    public ATMState getState() {
        return state;
    }
}
```

### GetATMAmountRequestDTO

The backend contract also declares a cash lookup. Payout will use it in step 5.

**Edit 09 · Create**  
`src/ATMMachine_StateDesignPattern/DTO/GetATMAmountRequestDTO.java`

```java
package ATMMachine_StateDesignPattern.DTO;

public class GetATMAmountRequestDTO {

    private final String atmId;

    public GetATMAmountRequestDTO(String atmId) {
        this.atmId = atmId;
    }

    public String getAtmId() {
        return atmId;
    }
}
```

### BackendAPI

Collect the three operations in one interface.

**Edit 10 · Create**  
`src/ATMMachine_StateDesignPattern/apis/BackendAPI.java`

```java
package ATMMachine_StateDesignPattern.apis;

import ATMMachine_StateDesignPattern.DTO.CreateTransactionRequestDTO;
import ATMMachine_StateDesignPattern.DTO.GetATMAmountRequestDTO;
import ATMMachine_StateDesignPattern.DTO.UpdateATMStateRequestDTO;

public interface BackendAPI {

    int createTransaction(CreateTransactionRequestDTO createTransactionDTO);

    boolean updateState(UpdateATMStateRequestDTO updateATMStateDTO);


    int getATMAMount(GetATMAmountRequestDTO getATMAmountRequestDTO);
}
```

### NodeBackendAPI

Use the original simulated responses. A random ID of zero triggers the original exception. Run again if that happens.

**Edit 11 · Create**  
`src/ATMMachine_StateDesignPattern/apis/NodeBackendAPI.java`

```java
package ATMMachine_StateDesignPattern.apis;

import ATMMachine_StateDesignPattern.DTO.CreateTransactionRequestDTO;
import ATMMachine_StateDesignPattern.DTO.GetATMAmountRequestDTO;
import ATMMachine_StateDesignPattern.DTO.UpdateATMStateRequestDTO;

public class NodeBackendAPI implements BackendAPI {
    // Should be only responsible for connecting to the backend and returning the response

    public int createTransaction(CreateTransactionRequestDTO createTransactionDTO) {
        // 1. Validations
//        if(createTransactionDTO.getAtmId() == null || createTransactionDTO.getAtmId().isEmpty()) {
//            throw new IllegalArgumentException("ATM ID cannot be null or empty");
//        }

        // 2. Connect to the backend
        // To mimic the backend call let's return a new random transaction ID

        // 3. Return the response
        return (int) (Math.random() * 1000);
    }

    @Override
    public boolean updateState(UpdateATMStateRequestDTO updateATMStateDTO) {

        // Assume that there is the implementation that calls the backend to update the state of the ATM

        return true; // mimiced response
    }

    @Override
    public int getATMAMount(GetATMAmountRequestDTO getATMAmountRequestDTO) {
        return 10000;
    }

}
```

### ATM

Store the State reference. Wait until the constructor is connected below before running the ATM. The added getState() returns that handler so Main can send the next event.

**Edit 12 · Create**  
`src/ATMMachine_StateDesignPattern/models/ATM.java`

```java
package ATMMachine_StateDesignPattern.models;

import ATMMachine_StateDesignPattern.DTO.UpdateATMStateRequestDTO;
import ATMMachine_StateDesignPattern.apis.BackendAPI;
import ATMMachine_StateDesignPattern.apis.NodeBackendAPI;
import ATMMachine_StateDesignPattern.state.State;

public class ATM {

    private final String atmId;
    private State state;
    private final BackendAPI backendAPI;

    public ATM(String atmId) {
        this.atmId = atmId;
        this.backendAPI = new NodeBackendAPI();
    }

    public String getAtmId() {
        return atmId;
    }

    public State getState() {
        return state;
    }

    public void changeState(State newState) {
        this.state = newState;
        // now call the server to persist the state on the server also
        this.backendAPI.updateState(new UpdateATMStateRequestDTO(this.atmId, newState.getState()));
    }

}
```

### ReadyForTransactionState

Create the transaction. Return the ID now. Step 3 will add the transition.

**Edit 13 · Create**  
`src/ATMMachine_StateDesignPattern/state/ReadyForTransactionState.java`

```java
package ATMMachine_StateDesignPattern.state;

import ATMMachine_StateDesignPattern.DTO.CreateTransactionRequestDTO;
import ATMMachine_StateDesignPattern.Enums.ATMState;
import ATMMachine_StateDesignPattern.apis.BackendAPI;
import ATMMachine_StateDesignPattern.apis.NodeBackendAPI;
import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.models.Card;

public class ReadyForTransactionState implements State {

    private final ATM atm;
    private final BackendAPI backendAPI;

    public ReadyForTransactionState(ATM atm) {
        this.atm = atm;
        this.backendAPI = new NodeBackendAPI();
    }

    @Override
    public int initTransaction() {
        CreateTransactionRequestDTO createTransactionDTO = new CreateTransactionRequestDTO(this.atm.getAtmId());

        int transactionId = this.backendAPI.createTransaction(createTransactionDTO);

        if(transactionId == 0) {
            throw new RuntimeException("Transaction could not be created");
        }

        return transactionId;
    }

    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        throw new IllegalStateException("Cannot read card details and pin without inserting card");
    }

    @Override
    public int dispenseCash(Card card,int amount, int transactionId) {
        throw new IllegalStateException("Cannot dispense cash without reading card details and pin");
    }

    @Override
    public void ejectCard() {
    throw new IllegalStateException("Cannot eject card without reading card details and pin");
    }

    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        throw new IllegalStateException("Cannot read cash withdraw details without reading card details and pin");
    }

    @Override
    public boolean cancelTransaction(int transactionId) {
        throw new IllegalStateException("Cannot cancel transaction without reading card details and pin");
    }

    @Override
    public ATMState getState() {
        return ATMState.READY_FOR_TRANSACTION;
    }
}
```

### Connect ATM to Ready

Now that both classes exist, add the Ready import and initialize the state in the constructor. Use this complete replacement.

**Edit 14 · Replace file**  
`src/ATMMachine_StateDesignPattern/models/ATM.java`

```java
package ATMMachine_StateDesignPattern.models;

import ATMMachine_StateDesignPattern.DTO.UpdateATMStateRequestDTO;
import ATMMachine_StateDesignPattern.apis.BackendAPI;
import ATMMachine_StateDesignPattern.apis.NodeBackendAPI;
import ATMMachine_StateDesignPattern.state.ReadyForTransactionState;
import ATMMachine_StateDesignPattern.state.State;

public class ATM {

    private final String atmId;
    private State state;
    private final BackendAPI backendAPI;

    public ATM(String atmId) {
        this.atmId = atmId;
        this.backendAPI = new NodeBackendAPI();
        this.state = new ReadyForTransactionState(this);
    }

    public String getAtmId() {
        return atmId;
    }

    public State getState() {
        return state;
    }

    public void changeState(State newState) {
        this.state = newState;
        // now call the server to persist the state on the server also
        this.backendAPI.updateState(new UpdateATMStateRequestDTO(this.atmId, newState.getState()));
    }

}
```

### Checkpoint 2 · Main

Expect an ID and READY_FOR_TRANSACTION. The first transition is still paused.

**Edit 15 · Replace file**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.models.ATM;

public class Main {
    public static void main(String[] args) {
        ATM atm = new ATM("ATM-01");
        int id = atm.getState().initTransaction();
        System.out.println("Transaction ID = " + id);
        System.out.println(atm.getState().getState());
    }
}
```

**Sample output**

```text
Transaction ID = 332
READY_FOR_TRANSACTION
```

## 03 ReadCardDetailsAndPinState

**Event** · `readCardDetailsAndPin(card, pin)` needs a concrete card and a manager. Build the Visa debit card, both manager implementations and their factory. Then connect Ready to PIN entry.

```mermaid
classDiagram
    Card <|-- VisaDebitCard
    Visa <|.. VisaDebitCard
    Debit <|.. VisaDebitCard
    CardManagerService <|.. DebitCardManagerService
    CardManagerService <|.. CreditCardManagerService
    CardManagerFactory ..> CardManagerService : selects
    ReadCardDetailsAndPinState --> "1" ATM : changes
    ReadCardDetailsAndPinState ..> CardManagerFactory : uses
```

### Visa

Declare the network operation.

**Edit 16 · Create**  
`src/ATMMachine_StateDesignPattern/models/Visa.java`

```java
package ATMMachine_StateDesignPattern.models;

public interface Visa {

    void connectToVisa();
}
```

### Debit

Declare the PIN payment operation.

**Edit 17 · Create**  
`src/ATMMachine_StateDesignPattern/models/Debit.java`

```java
package ATMMachine_StateDesignPattern.models;

public interface Debit {

    void makePinPayment();
}
```

### VisaDebitCard

Combine both interfaces with the Card class created in step 1.

**Edit 18 · Create**  
`src/ATMMachine_StateDesignPattern/models/VisaDebitCard.java`

```java
package ATMMachine_StateDesignPattern.models;

import ATMMachine_StateDesignPattern.Enums.CardType;

public class VisaDebitCard extends Card implements Visa, Debit  {

    public VisaDebitCard(long cardNumber, int pin, String name, CardType cardType, String bankName) {
        super(cardNumber, pin, name, cardType, bankName);
    }

    @Override
    public void makePinPayment() {
        this.connectToVisa();
        System.out.println("Making payment with pin");
    }

    @Override
    public void connectToVisa() {
        System.out.println("Connecting to Visa");
    }
}
```

### CardManagerService

Define validation, withdrawal approval and transaction execution.

**Edit 19 · Create**  
`src/ATMMachine_StateDesignPattern/services/CardManagerService.java`

```java
package ATMMachine_StateDesignPattern.services;

import ATMMachine_StateDesignPattern.models.Card;

public interface CardManagerService {

    boolean validateCard(Card card, String pin);

    boolean validateWithdrawl(int transactionId, double amount);

    boolean doTransaction(Card card, double amount, int transactionId);

}
```

### DebitCardManagerService

The demo selects this implementation. All three methods return true.

**Edit 20 · Create**  
`src/ATMMachine_StateDesignPattern/services/DebitCardManagerService.java`

```java
package ATMMachine_StateDesignPattern.services;

import ATMMachine_StateDesignPattern.models.Card;

public class DebitCardManagerService implements CardManagerService{
    @Override
    public boolean validateCard(Card card, String pin) {
        // ideally we should make these also connect to API
        return true;
    }

    @Override
    public boolean validateWithdrawl(int transactionId, double amount) {
        // ideally we should make these also connect to API
        return true;
    }

    @Override
    public boolean doTransaction(Card card, double amount, int transactionId) {
        // ideally we should make these also connect to API
        return true;
    }
}
```

### CreditCardManagerService

The factory references this implementation too, even for a debit-only demo.

**Edit 21 · Create**  
`src/ATMMachine_StateDesignPattern/services/CreditCardManagerService.java`

```java
package ATMMachine_StateDesignPattern.services;

import ATMMachine_StateDesignPattern.models.Card;

public class CreditCardManagerService implements CardManagerService{
    @Override
    public boolean validateCard(Card card, String pin) {
        return true;
    }

    @Override
    public boolean validateWithdrawl(int transactionId, double amount) {
        return true;
    }

    @Override
    public boolean doTransaction(Card card, double amount, int transactionId) {
        // maybe we could have utilised the methods of card interfaces
        return true;
    }
}
```

### CardManagerFactory

Choose the manager from card.getCardType().

**Edit 22 · Create**  
`src/ATMMachine_StateDesignPattern/factories/CardManagerFactory.java`

```java
package ATMMachine_StateDesignPattern.factories;

import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.services.CardManagerService;
import ATMMachine_StateDesignPattern.services.CreditCardManagerService;
import ATMMachine_StateDesignPattern.services.DebitCardManagerService;

public class CardManagerFactory {

        public static CardManagerService getCardManager(CardType cardType) {
            CardManagerService cardManagerService = null;
            if(cardType.equals(CardType.DEBIT)) {
                cardManagerService = new DebitCardManagerService();
            } else if(cardType.equals(CardType.CREDIT)) {
                cardManagerService = new CreditCardManagerService();
            } else {
                throw new IllegalArgumentException("Invalid Card Type");
            }

            return cardManagerService;
        }
}
```

### ReadCardDetailsAndPinState

Check the card. Add the success transition in step 4 and rejection in step 6. Cancellation can already return to Ready.

**Edit 23 · Create**  
`src/ATMMachine_StateDesignPattern/state/ReadCardDetailsAndPinState.java`

```java
package ATMMachine_StateDesignPattern.state;

import ATMMachine_StateDesignPattern.Enums.ATMState;
import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.factories.CardManagerFactory;
import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.services.CardManagerService;

public class ReadCardDetailsAndPinState implements State {
    private final ATM atm;

    public ReadCardDetailsAndPinState(ATM atm) {
        this.atm = atm;
    }

    @Override
    public int initTransaction() {
        throw new IllegalStateException("Cannot init transaction while reading card details and pin");
    }

    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isCardValid = manager.validateCard(card, pin);
        return isCardValid;
    }

    @Override
    public int dispenseCash(Card card, int amount, int transactionId) {
        throw new IllegalStateException("Cannot dispense cash while reading card details and pin");
    }

    @Override
    public void ejectCard() {
        throw new IllegalStateException("Cannot eject card while reading card details and pin");
    }

    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        throw new IllegalStateException("Cannot read cash withdraw details while reading card details and pin");
    }

    @Override
    public boolean cancelTransaction(int transactionId) {
        try {
            this.atm.changeState(new ReadyForTransactionState(this.atm));
            return true;
        } catch (Exception e) {
            throw new IllegalStateException("Cannot cancel transaction while reading card details and pin");
        }
    }

    @Override
    public ATMState getState() {
        return ATMState.READ_CARD_DETAILS_AND_PIN;
    }
}
```

### Connect ReadyForTransactionState

The transaction can now advance to PIN entry.

**Edit 24 · Replace method initTransaction()**  
`src/ATMMachine_StateDesignPattern/state/ReadyForTransactionState.java`

```java
    @Override
    public int initTransaction() {
        CreateTransactionRequestDTO createTransactionDTO = new CreateTransactionRequestDTO(this.atm.getAtmId());

        int transactionId = this.backendAPI.createTransaction(createTransactionDTO);

        if(transactionId == 0) {
            throw new RuntimeException("Transaction could not be created");
        }

        // Now that we have the transactionId from the backend, we should move the ATM to the next state
        this.atm.changeState(new ReadCardDetailsAndPinState(this.atm));
        return transactionId;
    }
```

### Checkpoint 3 · Main

The machine now reaches PIN entry. Valid is true, but the amount screen comes next.

**Edit 25 · Replace file**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.models.VisaDebitCard;

public class Main {
    public static void main(String[] args) {
        ATM atm = new ATM("ATM-01");
        Card card = new VisaDebitCard(12345678L, 1234, "Demo User", CardType.DEBIT, "Demo Bank");
        int id = atm.getState().initTransaction();
        System.out.println("Transaction ID = " + id);
        boolean valid = atm.getState().readCardDetailsAndPin(card, "1234");
        System.out.println("Valid = " + valid);
        if (!valid) return;
        System.out.println(atm.getState().getState());
    }
}
```

**Sample output**

```text
Transaction ID = 330
Valid = true
READ_CARD_DETAILS_AND_PIN
```

## 04 ReadingCashWithdrawlDetailsState

**Event** · `readCashWithdrawDetails(card, transactionId, amount)` reuses the factory and manager. Add just one class. Keep the spelling Withdrawl in your original filename.

```mermaid
classDiagram
    State <|.. ReadingCashWithdrawlDetailsState
    ReadCardDetailsAndPinState ..> ReadingCashWithdrawlDetailsState : valid PIN
    ReadingCashWithdrawlDetailsState --> "1" ATM : changes
    ReadingCashWithdrawlDetailsState ..> CardManagerService : validates
```

### ReadingCashWithdrawlDetailsState

Approval and rejection become active in steps 5 and 6. No cash moves during this check.

**Edit 26 · Create**  
`src/ATMMachine_StateDesignPattern/state/ReadingCashWithdrawlDetailsState.java`

```java
package ATMMachine_StateDesignPattern.state;

import ATMMachine_StateDesignPattern.Enums.ATMState;
import ATMMachine_StateDesignPattern.factories.CardManagerFactory;
import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.services.CardManagerService;

public class ReadingCashWithdrawlDetailsState implements State {

    private final ATM atm;

    public ReadingCashWithdrawlDetailsState(ATM atm) {
        this.atm = atm;
    }

    @Override
    public int initTransaction() {
        throw new IllegalStateException("Cannot init transaction while reading cash withdraw details");
    }

    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        throw new IllegalStateException("Cannot read card details and pin without inserting card");
    }

    @Override
    public int dispenseCash(Card card, int amount, int transactionId) {
        throw new IllegalStateException("Cannot dispense cash without reading card details and pin");
    }

    @Override
    public void ejectCard() {
        throw new IllegalStateException("Cannot eject card without reading card details and pin");
    }

    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isWithdrawlValid = manager.validateWithdrawl(transactionId, amount);

        return isWithdrawlValid;
    }

    @Override
    public boolean cancelTransaction(int transactionId) {
        this.atm.changeState(new ReadyForTransactionState(this.atm));
        return true;
    }

    @Override
    public ATMState getState() {
        return ATMState.READING_CASH_WITHDRAW_DETAILS;
    }
}
```

### Connect ReadCardDetailsAndPinState

A valid card opens amount entry.

**Edit 27 · Replace method readCardDetailsAndPin()**  
`src/ATMMachine_StateDesignPattern/state/ReadCardDetailsAndPinState.java`

```java
    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isCardValid = manager.validateCard(card, pin);
        if(isCardValid) {
            this.atm.changeState(new ReadingCashWithdrawlDetailsState(this.atm));
        }
        return isCardValid;
    }
```

### Checkpoint 4 · Main

Request 2,000. Approval should print true. The ATM is still on the amount screen.

**Edit 28 · Replace file**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.models.VisaDebitCard;

public class Main {
    public static void main(String[] args) {
        ATM atm = new ATM("ATM-01");
        Card card = new VisaDebitCard(12345678L, 1234, "Demo User", CardType.DEBIT, "Demo Bank");
        int id = atm.getState().initTransaction();
        System.out.println("Transaction ID = " + id);
        boolean valid = atm.getState().readCardDetailsAndPin(card, "1234");
        System.out.println("Valid = " + valid);
        if (!valid) return;
        boolean approved = atm.getState().readCashWithdrawDetails(card, id, 2000);
        System.out.println("Approved = " + approved);
        if (!approved) return;
        System.out.println(atm.getState().getState());
    }
}
```

**Sample output**

```text
Transaction ID = 586
Valid = true
Approved = true
READING_CASH_WITHDRAW_DETAILS
```

## 05 DispensingCashState

**Event** · `dispenseCash(card, amount, transactionId)` needs a dispenser. Build its interface and implementation before adding the state. Notice that amount and transaction ID swap positions compared with step 4.

```mermaid
classDiagram
    State <|.. DispensingCashState
    ReadingCashWithdrawlDetailsState ..> DispensingCashState : approved
    DispensingCashState --> "1" CashDispenserService : pays
    CashDispenserService <|.. CashDispenseServiceImpl
    CashDispenseServiceImpl --> "1" BackendAPI : reads cash
```

### CashDispenserService

Describe the payout operation.

**Edit 29 · Create**  
`src/ATMMachine_StateDesignPattern/services/CashDispenserService.java`

```java
package ATMMachine_StateDesignPattern.services;

import ATMMachine_StateDesignPattern.models.ATM;

public interface CashDispenserService {

    public void dispenseCash(ATM atm, int amount);
}
```

### CashDispenseServiceImpl

Read the simulated cash amount through the DTO from step 2. Reject a payout above 10,000.

**Edit 30 · Create**  
`src/ATMMachine_StateDesignPattern/services/CashDispenseServiceImpl.java`

```java
package ATMMachine_StateDesignPattern.services;

import ATMMachine_StateDesignPattern.DTO.GetATMAmountRequestDTO;
import ATMMachine_StateDesignPattern.apis.BackendAPI;
import ATMMachine_StateDesignPattern.apis.NodeBackendAPI;
import ATMMachine_StateDesignPattern.models.ATM;

public class CashDispenseServiceImpl implements CashDispenserService {

    private final BackendAPI backendAPI;

    public CashDispenseServiceImpl() {
        this.backendAPI = new NodeBackendAPI();
    }

    @Override
    public void dispenseCash(ATM atm, int amount) {
        // call the server to dispense the cash
        int atmAmount = this.backendAPI.getATMAMount(new GetATMAmountRequestDTO(atm.getAtmId()));

        if(atmAmount < amount) {
            throw new RuntimeException("ATM does not have enough cash to dispense");
        }

        System.out.println("Dispensing cash: " + amount);

    }
}
```

### DispensingCashState

Call doTransaction, then the cash dispenser. Ejection is the only missing screen.

**Edit 31 · Create**  
`src/ATMMachine_StateDesignPattern/state/DispensingCashState.java`

```java
package ATMMachine_StateDesignPattern.state;

import ATMMachine_StateDesignPattern.Enums.ATMState;
import ATMMachine_StateDesignPattern.factories.CardManagerFactory;
import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.services.CardManagerService;
import ATMMachine_StateDesignPattern.services.CashDispenseServiceImpl;
import ATMMachine_StateDesignPattern.services.CashDispenserService;

public class DispensingCashState implements State {
    private final ATM atm;
    private final CashDispenserService cashDispenserService;

    public DispensingCashState(ATM atm) {
        this.atm = atm;
        this.cashDispenserService = new CashDispenseServiceImpl();
    }

    @Override
    public int initTransaction() {
        throw new IllegalStateException("Cannot init transaction while dispensing cash");
    }

    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        throw new IllegalStateException("Cannot read card details and pin while dispensing cash");
    }

    @Override
    public int dispenseCash(Card card, int amount, int transactionId) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isTxnSuccessful = manager.doTransaction(card, amount, transactionId);
        if(isTxnSuccessful) {
            this.cashDispenserService.dispenseCash(this.atm, amount);

        } else {
            System.out.println("Something went wrong");
        }

        return amount;
    }

    @Override
    public void ejectCard() {
        throw new IllegalStateException("Cannot eject card while dispensing cash");
    }

    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        throw new IllegalStateException("Cannot read cash withdraw details while dispensing cash");
    }

    @Override
    public boolean cancelTransaction(int transactionId) {
        throw new IllegalStateException("Cannot cancel transaction while dispensing cash");
    }

    @Override
    public ATMState getState() {
        return ATMState.DISPENSING_CASH;
    }
}
```

### Connect ReadingCashWithdrawlDetailsState

An approved amount now opens the payout screen.

**Edit 32 · Replace method readCashWithdrawDetails()**  
`src/ATMMachine_StateDesignPattern/state/ReadingCashWithdrawlDetailsState.java`

```java
    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isWithdrawlValid = manager.validateWithdrawl(transactionId, amount);
        if(isWithdrawlValid) {
            this.atm.changeState(new DispensingCashState(this.atm));
        }

        return isWithdrawlValid;
    }
```

### Checkpoint 5 · Main

Look for the payout message. Run the program once per test. The ejection transition is still paused.

**Edit 33 · Replace file**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.models.VisaDebitCard;

public class Main {
    public static void main(String[] args) {
        ATM atm = new ATM("ATM-01");
        Card card = new VisaDebitCard(12345678L, 1234, "Demo User", CardType.DEBIT, "Demo Bank");
        int id = atm.getState().initTransaction();
        System.out.println("Transaction ID = " + id);
        boolean valid = atm.getState().readCardDetailsAndPin(card, "1234");
        System.out.println("Valid = " + valid);
        if (!valid) return;
        boolean approved = atm.getState().readCashWithdrawDetails(card, id, 2000);
        System.out.println("Approved = " + approved);
        if (!approved) return;
        atm.getState().dispenseCash(card, 2000, id);
        System.out.println(atm.getState().getState());
    }
}
```

**Sample output**

```text
Transaction ID = 942
Valid = true
Approved = true
Dispensing cash: 2000
DISPENSING_CASH
```

## 06 EjectingCardState

**Event** · `ejectCard()` returns the machine to its original state. Connect all three routes to ejection, including the two rejection paths.

```mermaid
classDiagram
    State <|.. EjectingCardState
    ReadCardDetailsAndPinState ..> EjectingCardState : rejected
    ReadingCashWithdrawlDetailsState ..> EjectingCardState : rejected
    DispensingCashState ..> EjectingCardState : finished
    EjectingCardState --> "1" ATM : changes
    EjectingCardState ..> ReadyForTransactionState : resets
```

### EjectingCardState

The next Ready handler already exists. This completes the loop.

**Edit 34 · Create**  
`src/ATMMachine_StateDesignPattern/state/EjectingCardState.java`

```java
package ATMMachine_StateDesignPattern.state;

import ATMMachine_StateDesignPattern.Enums.ATMState;
import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.models.Card;

public class EjectingCardState implements State{

    private final ATM atm;

    public EjectingCardState(ATM atm) {
        this.atm = atm;
    }

    @Override
    public int initTransaction() {
        throw new IllegalStateException("Cannot init transaction while ejecting card");
    }

    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        throw new IllegalStateException("Cannot read card details and pin while ejecting card");
    }

    @Override
    public int dispenseCash(Card card, int amount, int transactionId) {
        throw new IllegalStateException("Cannot dispense cash while ejecting card");
    }

    @Override
    public void ejectCard() {
        System.out.println("Card ejected, please take it");
        this.atm.changeState(new ReadyForTransactionState(this.atm));
    }

    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        throw new IllegalStateException("Cannot read cash withdraw details while ejecting card");
    }

    @Override
    public boolean cancelTransaction(int transactionId) {
        throw new IllegalStateException("Cannot cancel transaction while ejecting card");
    }

    @Override
    public ATMState getState() {
        return ATMState.EJECTING_CARD;
    }
}
```

### Connect ReadCardDetailsAndPinState

Connect the rejection path to card ejection.

**Edit 35 · Replace method readCardDetailsAndPin()**  
`src/ATMMachine_StateDesignPattern/state/ReadCardDetailsAndPinState.java`

```java
    @Override
    public boolean readCardDetailsAndPin(Card card, String pin) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isCardValid = manager.validateCard(card, pin);
        if(isCardValid) {
            this.atm.changeState(new ReadingCashWithdrawlDetailsState(this.atm));
        } else {
            this.atm.changeState(new EjectingCardState(this.atm));
        }
        return isCardValid;
    }
```

### Connect ReadingCashWithdrawlDetailsState

Connect the rejection path to card ejection.

**Edit 36 · Replace method readCashWithdrawDetails()**  
`src/ATMMachine_StateDesignPattern/state/ReadingCashWithdrawlDetailsState.java`

```java
    @Override
    public boolean readCashWithdrawDetails(Card card, int transactionId, int amount) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isWithdrawlValid = manager.validateWithdrawl(transactionId, amount);
        if(isWithdrawlValid) {
            this.atm.changeState(new DispensingCashState(this.atm));
        } else {
            this.atm.changeState(new EjectingCardState(this.atm));
        }

        return isWithdrawlValid;
    }
```

### Connect DispensingCashState

After payout, switch to ejection so the same request cannot dispense twice.

**Edit 37 · Replace method dispenseCash()**  
`src/ATMMachine_StateDesignPattern/state/DispensingCashState.java`

```java
    @Override
    public int dispenseCash(Card card, int amount, int transactionId) {
        CardManagerService manager = CardManagerFactory.getCardManager(card.getCardType());
        boolean isTxnSuccessful = manager.doTransaction(card, amount, transactionId);
        if(isTxnSuccessful) {
            this.cashDispenserService.dispenseCash(this.atm, amount);

        } else {
            System.out.println("Something went wrong");
        }
        this.atm.changeState(new EjectingCardState(this.atm));

        return amount;
    }
```

### Checkpoint 6 · Main

Verify that the last two state labels are EJECTING_CARD and READY_FOR_TRANSACTION.

**Edit 38 · Replace file**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.models.VisaDebitCard;

public class Main {
    public static void main(String[] args) {
        ATM atm = new ATM("ATM-01");
        Card card = new VisaDebitCard(12345678L, 1234, "Demo User", CardType.DEBIT, "Demo Bank");
        int id = atm.getState().initTransaction();
        System.out.println("Transaction ID = " + id);
        boolean valid = atm.getState().readCardDetailsAndPin(card, "1234");
        System.out.println("Valid = " + valid);
        if (!valid) return;
        boolean approved = atm.getState().readCashWithdrawDetails(card, id, 2000);
        System.out.println("Approved = " + approved);
        if (!approved) return;
        atm.getState().dispenseCash(card, 2000, id);
        System.out.println(atm.getState().getState());
        atm.getState().ejectCard();
        System.out.println(atm.getState().getState());
    }
}
```

**Sample output**

```text
Transaction ID = 739
Valid = true
Approved = true
Dispensing cash: 2000
EJECTING_CARD
Card ejected, please take it
READY_FOR_TRANSACTION
```

## 07 Full Main

Replace the checkpoint runner with the full example. The first `getState()` returns the active handler. The second returns its enum label. Fetch the handler again after every transition.

### Complete Main.java

Trace one withdrawal from start to finish. A rejected card or amount skips payout and reaches ejection.

**Edit 39 · Replace file**  
`src/ATMMachine_StateDesignPattern/Main.java`

```java
package ATMMachine_StateDesignPattern;

import ATMMachine_StateDesignPattern.Enums.CardType;
import ATMMachine_StateDesignPattern.models.ATM;
import ATMMachine_StateDesignPattern.models.Card;
import ATMMachine_StateDesignPattern.models.VisaDebitCard;

public class Main {
    public static void main(String[] args) {
        ATM atm = new ATM("ATM-01");
        Card card = new VisaDebitCard(12345678L, 1234, "Demo User", CardType.DEBIT, "Demo Bank");
        int amount = 2000;

        printState(atm);

        // 1. Start a transaction.
        int transactionId = atm.getState().initTransaction();
        System.out.println("Transaction ID = " + transactionId);
        printState(atm);

        // 2. Read the card and PIN.
        boolean validCard = atm.getState().readCardDetailsAndPin(card, "1234");
        printState(atm);

        if (validCard) {
            // 3. Validate the withdrawal amount.
            boolean approved = atm.getState().readCashWithdrawDetails(card, transactionId, amount);
            printState(atm);

            if (approved) {
                // 4. Dispense the approved amount.
                atm.getState().dispenseCash(card, amount, transactionId);
                printState(atm);
            }
        }

        // 5. Return the card and reset the ATM.
        atm.getState().ejectCard();
        printState(atm);
    }

    private static void printState(ATM atm) {
        System.out.println(atm.getState().getState());
    }
}
```

**Sample output**

```text
READY_FOR_TRANSACTION
Transaction ID = 79
READ_CARD_DETAILS_AND_PIN
READING_CASH_WITHDRAW_DETAILS
DISPENSING_CASH
Dispensing cash: 2000
EJECTING_CARD
Card ejected, please take it
READY_FOR_TRANSACTION
```

## 08 Remaining types

These three original types are outside the Visa debit withdrawal path. Add them to complete the original package structure. Main stays unchanged.

### CardNetworkType

List the network names.

**Edit 40 · Create**  
`src/ATMMachine_StateDesignPattern/Enums/CardNetworkType.java`

```java
package ATMMachine_StateDesignPattern.Enums;

public enum CardNetworkType {
    VISA,
    MASTERCARD,
    AMERICAN_EXPRESS,
    RUPAY,
    DISCOVER;
}
```

### MasterCard

Keep the second network interface.

**Edit 41 · Create**  
`src/ATMMachine_StateDesignPattern/models/MasterCard.java`

```java
package ATMMachine_StateDesignPattern.models;

public interface MasterCard {

    void connectToMasterCard();
}
```

### Credit

Keep the credit payment interface.

**Edit 42 · Create**  
`src/ATMMachine_StateDesignPattern/models/Credit.java`

```java
package ATMMachine_StateDesignPattern.models;

public interface Credit {

    void makePinPayment();
}
```


After the final three files, build once more and rerun Main. Its output follows the same sequence as checkpoint 7.

## Run and trace

From a project folder whose path has no spaces, use Windows Command Prompt to compile every Java file, including the three optional types.

```cmd
dir /s /b src\*.java > sources.txt
javac -d out @sources.txt
java -cp out ATMMachine_StateDesignPattern.Main
```

| Current screen | Method called | Next screen on success |
|---|---|---|
| Ready | `initTransaction()` | PIN |
| PIN | `readCardDetailsAndPin(card, "1234")` | Amount |
| Amount | `readCashWithdrawDetails(card, id, 2000)` | Dispense |
| Dispense | `dispenseCash(card, 2000, id)` | Eject |
| Eject | `ejectCard()` | Ready |

**Debugger exercise** · Put a breakpoint on `this.state = newState;` inside `ATM.changeState()`. Run the final Main in debug mode. Each time it stops, compare the current handler with `newState`. You should see the five transitions above.

**What the original mocks do** · The transaction ID varies between runs. Both card managers always approve, so changing the PIN cannot trigger rejection. The backend always reports 10,000 and never deducts cash. The dispenser checks stock after the mock transaction. Requesting 11,000 throws before ejection. Use dummy data only.
