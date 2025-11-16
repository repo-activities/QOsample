# Menu Item Modifications Implementation Plan

## Overview
This document outlines the step-by-step implementation of menu item modifications (sizes, toppings, add-ons) for the QuickOrder system.

---

## Phase 1: Database Schema Updates

### Step 1.1: Update Inventory Model
**File:** `src/models/inventory.js`

Add a new `modifications` field to store modification types and options:

```javascript
modifications: [{
    name: String,              // e.g., "Size", "Toppings", "Add-ons"
    type: String,              // "single-select" or "multi-select"
    required: Boolean,         // whether selection is mandatory
    options: [{
        label: String,         // e.g., "Small", "Medium", "Large"
        priceModifier: Number  // additional price for this option (e.g., +50, +100)
    }]
}]
```

**Example:**
```json
{
  "itemName": "Cheese Burger",
  "price": 79,
  "modifications": [
    {
      "name": "Size",
      "type": "single-select",
      "required": true,
      "options": [
        { "label": "Regular", "priceModifier": 0 },
        { "label": "Large", "priceModifier": 30 },
        { "label": "Extra Large", "priceModifier": 50 }
      ]
    },
    {
      "name": "Extra Toppings",
      "type": "multi-select",
      "required": false,
      "options": [
        { "label": "Extra Cheese", "priceModifier": 15 },
        { "label": "Extra Bacon", "priceModifier": 20 },
        { "label": "Onions", "priceModifier": 5 }
      ]
    }
  ]
}
```

---

## Phase 2: Frontend - Menu Display

### Step 2.1: Create Modification Modal Component
**File:** `public/js/components/modification-modal.component.js` (NEW)

Create a reusable modal component that:
- Displays modifications for selected item
- Handles single-select (radio buttons) and multi-select (checkboxes)
- Calculates total price with modifiers
- Passes selected modifications back to cart

### Step 2.2: Update Menu.html
**File:** `public/menu.html`

Add modal container for modification selection:
```html
<div id="modificationModal" class="modal">
    <div class="modal-content modification-modal">
        <!-- Dynamic content populated by modification-modal.component.js -->
    </div>
</div>
```

### Step 2.3: Update Menu.js
**File:** `public/js/menu.js`

Modify the menu card rendering to:
- Check if item has modifications
- Show "Customize" button instead of just checkbox
- Open modification modal on button click
- Pass item data to modal component
- Store selected modifications in cart item object

**Updated cart item structure:**
```javascript
{
    id: itemId,
    name: itemName,
    quantity: qty,
    price: basePrice,
    selectedModifications: {
        "Size": "Large",
        "Extra Toppings": ["Extra Cheese", "Extra Bacon"]
    },
    totalPrice: calculatedPriceWithModifiers
}
```

### Step 2.4: Add CSS for Modification Modal
**File:** `public/css/modifications.css` (NEW)

Styles for:
- Modal overlay and container
- Modification groups
- Radio buttons and checkboxes
- Price calculation display
- Action buttons (Cancel, Confirm)

---

## Phase 3: Order Flow Updates

### Step 3.1: Update Ordered List Display
**File:** `public/orderedList.html` & `public/js/orderedList.js`

Show modifications breakdown:
```
Item: Cheese Burger (Regular)
  - Size: Large (+₱30)
  - Extra Toppings: Extra Cheese (+₱15), Extra Bacon (+₱20)
Subtotal: ₱144 (79 + 30 + 15 + 20)
```

### Step 3.2: Update Order Summary
**File:** `public/paymentMethods.html` & `public/js/paymentMethods.js`

Display same breakdown in order confirmation

### Step 3.3: Update Receipt Display
**File:** `public/receipt.html`

Show final itemized list with modifications

---

## Phase 4: Backend Updates

### Step 4.1: Update Order Model
**File:** `src/models/order.js`

Modify items array structure to include modifications:
```javascript
items: [{
    itemId: String,
    name: String,
    quantity: Number,
    price: Number,           // base price
    selectedModifications: {
        type: Map,
        of: mongoose.Schema.Types.Mixed  // flexible structure
    },
    modificationCharges: Number,         // total modification cost
    itemTotal: Number                    // price * qty + modificationCharges
}]
```

### Step 4.2: Add Validation Middleware
**File:** `src/middleware/validation.js`

Create validation for:
- Required modifications are selected
- Selected options exist in original item definition
- No price manipulation attempts

### Step 4.3: Update Inventory Route
**File:** `src/routes/inventory.js`

When creating/updating items:
- Allow adding modification definitions
- Validate modification structure
- Support partial updates for modifications

---

## Phase 5: Admin Panel Updates

### Step 5.1: Create Modification Manager UI
**File:** `public/Admin.html` (Add to Inventory Tab)

Add interface to:
- Define modification types (Size, Toppings, Add-ons)
- Add/edit/remove modification options
- Set price modifiers for each option
- Mark modifications as required/optional
- Set single-select vs multi-select

### Step 5.2: Add Modification Editor Component
**File:** `public/js/components/modification-editor.component.js` (NEW)

Frontend component for:
- Building modification JSON structure
- Visual builder for modification options
- Real-time preview of modification impact

### Step 5.3: Update Owner Dashboard
**File:** `public/Owner.html`

Include modification management in Inventory section with enhanced capabilities:
- View all items with their modifications
- Edit modifications for multiple items at once
- Track which items have modifications configured
- Analytics on which modifications are most popular
- Bulk modification assignment to similar items

### Step 5.4: Create Owner-Specific Modification Analytics
**File:** `src/routes/reports.js` (Add new endpoint)

Add new endpoint: `GET /api/reports/modifications`
Query parameters:
- `startDate` (YYYY-MM-DD)
- `endDate` (YYYY-MM-DD)

Returns:
```json
{
  "mostPopularModifications": [
    {
      "itemName": "Cheese Burger",
      "modification": "Size",
      "options": [
        { "label": "Large", "count": 45, "revenue": 1350 },
        { "label": "Extra Large", "count": 28, "revenue": 1400 }
      ]
    }
  ],
  "modificationRevenue": {
    "total": 5250,
    "byModificationType": {
      "Size": 2750,
      "Toppings": 2500
    }
  },
  "itemsWithHighestModificationRate": [
    { "itemName": "Cheese Burger", "ordersWithMods": 73, "totalOrders": 100, "rate": "73%" }
  ]
}
```

### Step 5.5: Add Modification Templates
**File:** `src/routes/inventory.js` (Add new endpoints)

Create preset modification templates:
- `POST /api/inventory/modification-templates` - Create template
- `GET /api/inventory/modification-templates` - List all templates
- `POST /api/inventory/apply-template` - Apply template to item/items

Templates include:
```json
{
  "name": "Standard Burger Sizes",
  "description": "Small, Regular, Large, Extra Large",
  "modifications": [
    {
      "name": "Size",
      "type": "single-select",
      "required": true,
      "options": [
        { "label": "Small", "priceModifier": -20 },
        { "label": "Regular", "priceModifier": 0 },
        { "label": "Large", "priceModifier": 30 },
        { "label": "Extra Large", "priceModifier": 50 }
      ]
    }
  ]
}
```

---

## Phase 5B: Owner Panel Advanced Features

### Step 5B.1: Modification Performance Dashboard
**File:** `public/Owner.html` (Add new tab: "Modification Analytics")**

Display:
- Most popular modifications (chart)
- Revenue generated from modifications
- Items with highest modification rate
- Customer preference trends
- Revenue impact analysis by modification

### Step 5B.2: Bulk Modification Management
**File:** `public/js/owner.js` (Add modification functions)**

Features:
- Apply modifications to multiple items simultaneously
- Use modification templates for consistency
- Clone modifications from one item to similar items (e.g., all burgers)
- Batch price modifier updates
- Modification consistency checking

### Step 5B.3: Modification Audit Log
**File:** `src/routes/reports.js` (Add modification history endpoint)**

Endpoint: `GET /api/reports/modification-audit`

Tracks:
- When modifications were added/edited/deleted
- Who made the change (admin/owner)
- What changed (before/after comparison)
- Impact on pricing

Response:
```json
[
  {
    "timestamp": "2025-11-16T10:30:00Z",
    "changedBy": "owner_id",
    "itemId": "item_id",
    "itemName": "Cheese Burger",
    "action": "modification_added",
    "details": {
      "modificationName": "Size",
      "newOptions": [...]
    }
  }
]
```

### Step 5B.4: Owner Modification Settings
**File:** `public/Owner.html` (Settings Panel)**

Allow owner to configure:
- Global modification rules (e.g., max toppings allowed)
- Default modification templates for new items
- Modification display preferences
- Price modifier caps/limits
- Required vs optional modification defaults

---

## Phase 5C: Integration with Owner Reports

### Step 5C.1: Enhanced Sales Reports
**File:** `src/routes/reports.js` (Update existing GET /api/reports/sales)**

Extend sales report to include:
- Sales breakdown by modification (how much revenue from sizes vs toppings)
- Popular modification combinations
- Average modification price per order
- Modification adoption rate

### Step 5C.2: Owner Dashboard Widget
**File:** `public/Owner.html` (Add widget to main dashboard)**

Quick stats widget showing:
- % of orders with modifications
- Total modification revenue (last 30 days)
- Top performing modification
- Recent modification activity

### Step 5C.3: Menu Item Performance
**File:** `public/Owner.html` (Extend inventory analytics)**

For each item show:
- Base sales without modifications
- Additional revenue from modifications
- Modification adoption percentage
- Customer preference data

---

## Owner Panel File Changes Summary

### Files to Modify (Owner Panel Related)
1. `public/Owner.html` - Add 3 new tabs:
   - Modification Manager (in Inventory)
   - Modification Analytics (new)
   - Modification Audit (new)

2. `public/js/owner.js` - Add functions:
   - `loadModificationManager()` - UI for editing modifications
   - `loadModificationAnalytics()` - Chart rendering
   - `applyModificationTemplate()` - Bulk operations
   - `cloneModifications()` - Copy mods between items
   - `loadAuditLog()` - Show modification history

3. `src/routes/reports.js` - Add endpoints:
   - `GET /api/reports/modifications` - Modification analytics
   - `GET /api/reports/modification-audit` - Audit trail

4. `src/routes/inventory.js` - Add endpoints:
   - `POST /api/inventory/modification-templates` - Create template
   - `GET /api/inventory/modification-templates` - List templates
   - `POST /api/inventory/apply-template` - Apply template
   - `POST /api/inventory/clone-modifications` - Clone to multiple items

5. `public/css/owner.css` - Add styles for:
   - Modification manager UI
   - Analytics charts
   - Audit log table

### New Files (Owner Panel)
1. `public/js/components/modification-templates.component.js` - Template UI
2. `public/js/components/modification-analytics.component.js` - Analytics widget

---

## Owner Panel Benefits

✅ **Analytics & Insights**
- See which modifications drive revenue
- Identify customer preferences
- Track modification trends

✅ **Efficiency & Consistency**
- Modification templates for quick setup
- Bulk operations to save time
- Clone modifications between similar items

✅ **Control & Auditing**
- Track all modification changes
- Audit trail for compliance
- Settings to enforce rules

✅ **Revenue Optimization**
- Understand modification revenue impact
- Adjust prices based on demand
- Identify high-margin modifications

✅ **Decision Making**
- Data-driven modification decisions
- Customer preference insights
- Performance trends over time

---

## Phase 6: Testing & Validation

### Step 6.1: Unit Tests
- Test modification price calculations
- Test required/optional modifications
- Test single vs multi-select logic

### Step 6.2: Integration Tests
- Test full order flow with modifications
- Test order submission with modifications
- Test receipt generation with modifications

### Step 6.3: Manual Testing Checklist
- [ ] Add modifications to menu item via admin
- [ ] Select item with modifications in menu
- [ ] Verify modification modal displays correctly
- [ ] Select single-select modification (Size)
- [ ] Select multi-select modifications (Toppings)
- [ ] Verify price calculation
- [ ] Add modified item to cart
- [ ] Verify ordered list shows modifications
- [ ] Verify payment summary shows modifications
- [ ] Verify receipt shows modifications
- [ ] Test with different quantities
- [ ] Test with required modifications (should block if not selected)

---

## Implementation Priority

### High Priority (Core Functionality)
1. Database schema update
2. Modification modal component
3. Menu.js updates for modal integration
4. Order model updates
5. Basic CSS styling

### Medium Priority (Completeness)
1. Ordered list display updates
2. Admin modification manager
3. Receipt display updates
4. Validation middleware

### Low Priority (Enhancement)
1. Advanced admin UI
2. Modification analytics
3. Performance optimization

---

## Estimated Timeline

- **Phase 1 (Database):** 1 hour
- **Phase 2 (Frontend Menu):** 4-5 hours
- **Phase 3 (Order Flow):** 2-3 hours
- **Phase 4 (Backend):** 2 hours
- **Phase 5 (Admin):** 3-4 hours
- **Phase 6 (Testing):** 2-3 hours

**Total: ~16-18 hours of development**

---

## File Summary

### Files to Create
1. `src/models/modifications.schema.js` (optional, can be embedded in inventory.js)
2. `public/js/components/modification-modal.component.js`
3. `public/js/components/modification-editor.component.js`
4. `public/css/modifications.css`

### Files to Modify
1. `src/models/inventory.js` - Add modifications field
2. `src/models/order.js` - Update items structure
3. `public/menu.html` - Add modal container
4. `public/js/menu.js` - Add modal integration
5. `public/orderedList.html` - Add modification display
6. `public/js/orderedList.js` - Update cart display logic
7. `public/paymentMethods.html` - Show modifications in summary
8. `public/receipt.html` - Show modifications in receipt
9. `public/Admin.html` - Add modification editor
10. `public/Owner.html` - Add modification editor
11. `src/middleware/validation.js` - Add modification validation
12. `src/routes/inventory.js` - Handle modification CRUD

---

## Database Migration

For existing items without modifications, they will simply have an empty `modifications` array and behave as before with no customization options.

New items can have modifications defined from the start via the admin interface.

---

## User Experience Flow

### Customer Flow:
1. Browse menu → Item shown with "Customize" button if modifications exist
2. Click "Customize" → Modification modal opens
3. Select required modifications (Size)
4. Optionally select add-ons (Toppings, Extra Sauce)
5. See total price updated in real-time
6. Click "Add to Cart" → Item added with modifications
7. Review in ordered list → See itemized breakdown
8. Complete order → Modifications saved in order

### Admin Flow:
1. Go to Inventory Management
2. Select item to edit
3. Add modification type (Size, Toppings, etc.)
4. Define options and price modifiers
5. Save item → Modifications live on menu

---

## Success Criteria

✅ Menu items can have multiple modification types
✅ Customers can customize items before ordering
✅ Price updates correctly based on selections
✅ Modifications appear in order summary and receipt
✅ Admin can manage modifications
✅ Required modifications cannot be skipped
✅ All modification data persists in database
✅ No performance degradation with modifications
