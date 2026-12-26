# How the simulator models the view

This simulator is **educational only**. Device boundaries, optical effects and some FOV conversions include explicitly labeled assumptions. AURA's derived horizontal/vertical field is not a confirmed optical measurement, and binocular overlap is not reconstructed. Physical fit, eyebox and real lens distortion cannot be validated from this simulation.

A window can feel smaller in a browser overview and larger inside a Quest because the canvas framing and the host headset's visible field differ. The target angles do not grow with that change in feel.

The web preview uses one full **fixed-gaze monocular field**, including peripheral vision, not a sweep obtained by turning the eye. A thin blue-grey outline in the Quest preview marks this reference separately from the device display FOV. Estimated sunglasses and fabric surrounds stay independent of the display FOV and are not shrunk to fit the Quest host view.
