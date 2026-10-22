import pandas as pd

# Define the morphological chart data for the dry fruit dispenser
data = {
    "Sub-Function / Feature": [
        "1. Storage & Feeding Mechanism",
        "2. Metering / Portioning",
        "3. Dispensing Actuation",
        "4. Anti-Jam / Clump Prevention",
        "5. User Interface & Control",
        "6. Power Source",
        "7. Housing / Container Material",
        "8. Preservation / Freshness"
    ],
    "Option 1": [
        "Vertical Gravity Feed (Funnel)",
        "Volume-based Cup / Rotary Pocket",
        "Servo Motor Push/Pull Gate",
        "Vibration Motor / Agitator",
        "Digital Touchscreen / LCD",
        "AC Wall Adapter",
        "Transparent Tritan / BPA-Free Plastic",
        "Silicone Gasket Seal"
    ],
    "Option 2": [
        "Rotating Carousel / Wheel",
        "Weight-based (Load Cell / Scale)",
        "Stepper Motor Auger Drive",
        "Internal Rotating Paddle",
        "Physical Portion Buttons (10g, 25g)",
        "Rechargeable Lithium Battery",
        "Stainless Steel + Glass Window",
        "Integrated Desiccant Holder"
    ],
    "Option 3": [
        "Horizontal Screw / Spiral Auger",
        "Time-based Shutter / Valve",
        "Manual Push Lever / Crank",
        "Anti-Stick Silicone Lining",
        "Rotary Dial / Knob",
        "AA / AAA Batteries",
        "Bamboo / Eco-Wood Exterior",
        "Vacuum Seal Module"
    ],
    "Option 4": [
        "Multi-Chamber Compartments",
        "Optical / Infrared Particle Counting",
        "Solenoid Flap Valve",
        "Air Puff / Pneumatic Pulse",
        "Smartphone App / Bluetooth",
        "USB-C Power Supply",
        "Opaque ABS Plastic",
        "UV-C Disinfection Light"
    ]
}

# Convert dictionary into a pandas DataFrame
df = pd.DataFrame(data)

# Save the DataFrame as an Excel file
output_file = "morphological_chart.xlsx"
df.to_excel(output_file, index=False)

print(f"Morphological chart successfully generated and saved as '{output_file}'!")