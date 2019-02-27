### Subsytems identified:

   **1.Input unit**

   **2.Mechanism unit**

   **3.Output unit**



## Interactions between subsystems
**Sub system 1** : **INPUT UNIT**

|-|Sub System 2|Sub System 3|
|-|------------|------------|
|Energy interaction|No|No|
|Data interaction|Yes|No|
|Material interaction|No|No|
|Spatial interaction|Yes|No|

**Justification**:

**Input Unit->Mechanism Unit(Data):** Input Unit sends a signal to Mechanism Unit to initiate the bending process by taking a desired shape as input from the user.

**Sub system 2** : **MECHANISM UNIT**


|-|Sub System 1|Sub System 3|
|-|------------|------------|
|Energy interaction|No|No|
|Data interaction|Yes|Yes|
|Material interaction|No|Yes|
|Spatial interaction|Yes|No|

**Justification**:

**Mechanism Unit->Input Unit(Data):** Mechanism Unit takes the command from the Input Unit to initiate the bending process by taking a desired shape as input from the user.

**Mechanism Unit->Output Unit(Data):** Mechanism Unit sends a signal as soon as the wire is bent in desired shape, so that the IR sensor detects the final product and hence LED light is glown to indicate the completion of the process. 

**Mechanism Unit->Output Unit(Material):** Mechanism Unit sends the bent wire to the Storing Unit where it dispenses it in a storage box.


**Sub system 3**  **OUTPUT UNIT**


|-|Sub System 1|Sub System 2|
|-|------------|------------|
|Energy interaction|No|No|
|Data interaction|No|Yes|
|Material interaction|No|Yes|
|Spatial interaction|No|No|

**Justification**:

**Output Unit->Mechanism Unit(Data):** Storing Unit receives the signal from the Mechanism Unit after the bending process due to which IR sensor senses the final bent wire and indicates the user by glowing a LED light.


**Output Unit->Mechanism Unit(Material):** Storing Unit receives the final bent wire from the Mechanism Unit and dispenses it in a storage box.
