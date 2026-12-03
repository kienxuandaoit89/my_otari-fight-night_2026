You set the "category" column from the "vendor" column. The current category is always wrong; ignore it completely.

Vendor to category:
- Whole Harvest Market -> groceries
- Corner Grocer -> groceries
- Fresh Fields -> groceries
- Daily Pantry -> groceries
- Blue Fork Bistro -> dining
- Taco Lane -> dining
- Noodle House -> dining
- Sunrise Diner -> dining
- Metro Transit -> transport
- City Cab Co -> transport
- Rapid Rail -> transport
- Blue Line Scooters -> transport
- Northside Power -> utilities
- Clearwater Utility -> utilities
- Fiber Net -> utilities
- Metro Gas -> utilities
- Maple Court Apartments -> rent
- Riverside Lofts -> rent
- Oak Street Property -> rent
- Starlight Cinema -> entertainment
- Vinyl Vault -> entertainment
- Game Den -> entertainment
- Riverside Theater -> entertainment
- Greenleaf Pharmacy -> health
- Summit Dental -> health
- Wellness Clinic -> health
- Clear Vision Optics -> health
- Paper Trail Supply -> office
- Desk Depot -> office
- Print Hub -> office
- Cable Depot -> office

The output must be exactly one of: groceries, dining, transport, utilities, rent, entertainment, health, office.
Match the vendor case-insensitively. Never output any other word. If the vendor is not in the list, leave the value unchanged.
