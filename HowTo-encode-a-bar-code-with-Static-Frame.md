## 1. Preparing the content of the ticket

Two ticket data formats are supported:

TLB Ticket Layout Barcode - a format description for text describing the ticket to be displayed
FCB Flexible Content Barcode - a structured ticket data format 

### TLB
```java
        TicketLayout layout = new TicketLayout();
        // add your content to the FBC ticket descrition
```

### FCB
```java
        IUicRailTicket ticket = new SimpleUicRailTicket();
    	// add your content to the FBC ticket descrition
```
## 2. Create an Encoder and add the ticket data and/or ticket layout data and the version of the frame and the version of the FCB ticket data 

```java
        Encoder encoder = new Encoder(ticket, layout, Encoder.UIC_BARCODE_TYPE_CLASSIC, <frame version>, <FCB version>);
```

## 2. Add data for the static frame header

```java
        encoder.setStaticHeaderParams(<ticketId>, <Language>);
```
## 3. Sign the data

```java
       encoder.signLevel1("1080", keyPair.getPrivate(), <algorithm OID>, <keyId>);
```
## 4. Encode the data

```java
       byte[] encoded = encoder.encode();
```

