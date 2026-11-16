# Vora — Requirements & UML Documentation

## 1. Project overview

Vora is a responsive bilingual restaurant menu and order-preparation website. Visitors can browse the menu, search for items, choose sizes and optional extras, build a cart, select delivery or pickup, enter customer details, choose a payment method, and hand the prepared order to the restaurant through WhatsApp.

## 2. Stakeholders

- **Customer:** browses the menu and prepares an order.
- **Restaurant staff:** receives the WhatsApp message and confirms the order manually.
- **Project maintainer:** updates menu content, prices, restaurant details, and styling in the source files.

## 3. Functional requirements

| ID | Requirement | Implementation |
|---|---|---|
| FR-01 | Display the restaurant name, tagline, hours, delivery fee, and minimum order. | `CONFIG` and `renderTop()` in `script.js`. |
| FR-02 | Display menu categories and menu items in Arabic and English. | `CATS`, `ITEMS`, `renderBar()`, and `renderMenu()`. |
| FR-03 | Allow customers to switch language and direction. | Language button and `applyLang()`. |
| FR-04 | Search menu item names and descriptions. | Search input and `matches()`. |
| FR-05 | Show item size options, extras, popular tags, and sold-out state. | Item data and `sheetHTML()` / `rowHTML()`. |
| FR-06 | Add items to the cart and change quantities or remove them. | `addLine()`, `lineQty()`, `quickInc()`, and `quickDec()`. |
| FR-07 | Calculate subtotal, delivery fee, free-delivery threshold, and total. | `subtotal()`, `fee()`, and `total()`. |
| FR-08 | Support delivery and pickup order types. | Cart form state and `cartHTML()`. |
| FR-09 | Validate customer name, Egyptian mobile number, delivery address, and minimum delivery order. | `normPhone()` and `send()`. |
| FR-10 | Support cash and InstaPay as displayed payment choices. | Payment controls and InstaPay details in `cartHTML()`. |
| FR-11 | Prepare an order message and open WhatsApp. | `buildMessage()` and `send()`. |
| FR-12 | Preserve cart and customer form values between page visits. | Safe local-storage wrapper and `persist()`. |

## 4. Non-functional requirements

- **Usability:** clear menu grouping, visible prices, simple cart controls, and bilingual labels.
- **Responsive design:** flexible content width, mobile-first layout, scrollable category chips, and viewport-aware dialogs.
- **Accessibility:** semantic landmarks, form labels, visible focus, keyboard operation for menu items, Escape-to-close dialogs, and focus containment in dialogs.
- **Maintainability:** content and behavior in JavaScript, presentation in CSS, and document structure in HTML.
- **Compatibility:** use standard HTML/CSS/JavaScript, provide fallback colors where `color-mix()` is unsupported, and avoid framework dependencies.
- **Privacy:** customer information is stored only in the current browser's local storage and included in the WhatsApp message only after the customer submits the order.

## 5. Use-case UML

```mermaid
flowchart LR
    Customer([Customer])
    Staff([Restaurant staff])
    subgraph Vora[ Vora Ordering Website ]
      Browse([Browse menu])
      Search([Search menu])
      Customize([Choose size and extras])
      Cart([Manage cart])
      Details([Enter order details])
      Payment([Choose payment display])
      Validate([Validate order])
      WhatsApp([Prepare WhatsApp order])
      Confirm([Confirm order manually])
    end
    Customer --> Browse
    Customer --> Search
    Customer --> Customize
    Customer --> Cart
    Customer --> Details
    Customer --> Payment
    Customer --> Validate
    Validate --> WhatsApp
    WhatsApp --> Staff
    Staff --> Confirm
```

## 6. Class / data-model UML

The implementation is procedural JavaScript rather than an object-oriented class hierarchy. This diagram documents its main data entities and relationships, not literal JavaScript classes.

```mermaid
classDiagram
  class RestaurantConfig {
    +name
    +tagline
    +hours
    +whatsapp
    +instapay
    +deliveryFee
    +freeDeliveryOver
    +minOrder
  }
  class Category {
    +id
    +n_ar
    +n_en
  }
  class MenuItem {
    +id
    +cat
    +name_ar
    +name_en
    +description_ar
    +description_en
    +price
    +sizes
    +extras
    +popular
    +soldOut
  }
  class CartLine {
    +uid
    +itemId
    +sizeIndex
    +extras
    +note
    +quantity
  }
  class CustomerOrder {
    +type
    +name
    +phone
    +address
    +notes
    +payment
    +subtotal
    +deliveryFee
    +total
  }
  Category "1" --> "0..*" MenuItem : groups
  MenuItem "1" --> "0..*" CartLine : selected as
  CartLine "*" --> "1" MenuItem : references
  CustomerOrder "1" o-- "1..*" CartLine : contains
  RestaurantConfig "1" --> "0..*" CustomerOrder : pricing and contact
```

## 7. Order submission sequence UML

```mermaid
sequenceDiagram
  actor Customer
  participant UI as Website UI
  participant State as Cart / Order State
  participant WA as WhatsApp
  actor Staff as Restaurant Staff
  Customer->>UI: Select item and options
  UI->>State: Add or update cart line
  Customer->>UI: Enter order details and payment choice
  Customer->>UI: Press Send order
  UI->>State: Validate fields and order minimum
  alt Invalid details
    State-->>UI: Validation errors
    UI-->>Customer: Show field errors
  else Valid order
    State->>State: Calculate totals and build message
    State-->>UI: WhatsApp URL with encoded message
    UI->>WA: Open prepared chat
    Customer->>WA: Press Send
    WA->>Staff: Deliver order message
    Staff-->>Customer: Confirm availability and order
  end
```

## 8. Test plan and acceptance checklist

| Test ID | Test | Expected result |
|---|---|---|
| T-01 | Load the home page. | Restaurant header, categories, and menu render without console errors. |
| T-02 | Switch Arabic/English. | Text and document direction switch correctly. |
| T-03 | Search for an Arabic or English menu term. | Matching items remain visible; non-matches are hidden. |
| T-04 | Add a simple item. | Cart count and subtotal increase. |
| T-05 | Add a sized item with extras. | Selected size and extras appear in the cart and affect the price. |
| T-06 | Increase/decrease cart quantity. | Quantity and total update; zero quantity removes the line. |
| T-07 | Select delivery / pickup. | Delivery fee and address requirement appear only for delivery. |
| T-08 | Submit invalid details. | Helpful validation messages appear and WhatsApp is not opened. |
| T-09 | Submit a valid order. | WhatsApp opens with item lines, customer details, and totals. |
| T-10 | Resize to a phone viewport. | No horizontal page overflow; controls remain usable. |
| T-11 | Navigate using keyboard. | Focus is visible; item cards open with Enter/Space; Escape closes dialogs. |
| T-12 | Reload after adding to cart. | Saved cart and form details are restored. |

## 9. Known scope limits / before public launch

- WhatsApp must be installed or available in the browser; the customer must press Send.
- There is no server-side order storage, live stock management, payment gateway, or automatic restaurant confirmation.
- The WhatsApp number, InstaPay handle, menu content, and prices should be confirmed by the restaurant owner before launch.
- Browser testing does not replace a final manual test on the restaurant's target phones and browsers.

### Automated checks performed on the delivered build

- JavaScript syntax check (`node --check`): passed.
- HTML structure and stylesheet/script references: passed.
- CSS stylesheet parsing (142 top-level rules): no parser errors.
- Chromium desktop interaction test: language switching, Arabic search, item customization, cart update, invalid-order validation, and Escape-to-close: passed with no page-level JavaScript errors.
- Chromium mobile viewport (375 × 812): passed with no horizontal overflow and no page-level JavaScript errors.
- Valid pickup order test: customer details validated and the expected `wa.me` URL was generated with the configured restaurant number and encoded order details.

The browser test confirms URL generation, not delivery of a real WhatsApp message. Actual WhatsApp handoff and final checks on target devices still need a manual test.
