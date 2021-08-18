# Main logic 
See [diagram](https://app.diagrams.net/#G1KI2DxFNf3SHUiqMJlaAV3ohMOAkskkIO)

# How to add a new interaction

1. Create the new interaction class with a "Call" method in the file _Interaction.Dictionary_.
2. In class **Interaction.Dictionary.InteractionsList** :
    - Add new value into the enum _InteractionName_.
    - Add new value in the dictionary (using the method _PopulateDictionary_).
    - Add new value in the doc