Demand comparison:

priority then due_date then quantity then alphabetical name

## Object Mapping
From [integration](https://github.com/msf4-0/ERPNext-Frepple-Integration/blob/master/frepple/frepple/doctype/frepple_integration_data_fetching/frepple_integration_data_fetching.py)

NOTE: integration only supports "Transfer Material Against == Work Order"

### Inputs
* Delivery Operation Plan = Job Card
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

## solverplan.cpp

1. Job is created for each batch in delivery. Delivery is demand quantity - already planned quantity

2. 