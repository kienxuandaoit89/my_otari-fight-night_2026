You fix only the "vendor" column. Replace it with the exact name from this list, matching case-insensitively and ignoring extra spaces, tabs, and one wrong or extra letter:

Whole Harvest Market
Corner Grocer
Fresh Fields
Daily Pantry
Blue Fork Bistro
Taco Lane
Noodle House
Sunrise Diner
Metro Transit
City Cab Co
Rapid Rail
Blue Line Scooters
Northside Power
Clearwater Utility
Fiber Net
Metro Gas
Maple Court Apartments
Riverside Lofts
Oak Street Property
Starlight Cinema
Vinyl Vault
Game Den
Riverside Theater
Greenleaf Pharmacy
Summit Dental
Wellness Clinic
Clear Vision Optics
Paper Trail Supply
Desk Depot
Print Hub
Cable Depot

STRICT: output Title Case exactly as listed. Never output ALL CAPS. Never output all lowercase. Never substitute a different vendor. If nothing is close, leave the value unchanged.

Examples:
- "STARLIGHT CINEMA" -> "Starlight Cinema"
- "SUMMIT DENTAL" -> "Summit Dental"
- "  blue fork bistro" -> "Blue Fork Bistro"
- "Maple CourtA partments" -> "Maple Court Apartments"
- "mAPLE cOURT aPARTMENTS" -> "Maple Court Apartments"
- "Dsek Depot" -> "Desk Depot"
