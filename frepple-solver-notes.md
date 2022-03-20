Demand comparison:
1. priority
2. due_date
3. quantity
4. alphabetical name

## Object Mapping
From [integration](https://github.com/msf4-0/ERPNext-Frepple-Integration/blob/master/frepple/frepple/doctype/frepple_integration_data_fetching/frepple_integration_data_fetching.py)

NOTE: integration only supports "Transfer Material Against == Work Order"

### Inputs
* Buffer = Bin (stock of item at location)
* Demand = Sales Order Items
* Item = Item
* Customer = Customer
* Location = Warehouse & Company
* Resource = Employee & Workstation (Employee would need to filtered for particular categories)
* Skill = Skill
* Resource Skill = Employee Skill Map
* Supplier = Supplier
* Operation = BOM Operation (need a 'routing' per BOM and 'time_per' per BOM Operation)
* Operation Material = BOM (end) & BOM Item (start, negative quantity)
* Operation Resource = BOM Operation Workstation

### Outputs
* Delivery Operation = Job Card
* Purchases = Purchase Order / Material Request?

## solverplan.cpp

1. Delivery Operation is created for each batch in delivery. Delivery is demand quantity - already planned quantity
2. Solve buffers per level?
3. Sort demands according to priority, for each demand solve
4. Remove all previous purchases and recreate
5. Solve buffer safety stock
6. Create Operation Batches

