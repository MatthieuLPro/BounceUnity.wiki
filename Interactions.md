# Main logic 
See [diagram](https://app.diagrams.net/#G1KI2DxFNf3SHUiqMJlaAV3ohMOAkskkIO)

# How to add a new interaction

1. Create the new interaction class with a "Call" method in the file _Interaction.Dictionary_.
2. In class **Interaction.Dictionary.InteractionsList** :
    - Add new value to the _InteractionName_ enum.
    - Add new value to the dictionary (using the method _PopulateDictionary_).
    - Add new information in the doc