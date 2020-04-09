### Overview
Using Firebot's effect system, you can build all sorts of complex chat and mixplay games. Here's an example setup of a "spin" gambling game.

## Example !spin game setup
1.  Create custom command with trigger: **!spin**
1.  Effects:
- **Conditional Effects** _(Verify user issued command correctly and that they have enough currency)_
  - If:
    - **Command Args Count** is less than **1**
    - **[Custom] $ensureNumber[$arg[1], 0]** is less than **0**
    - **[Custom] $currency["YOUR CURRENCY NAME", $user]** is less than **$arg[1]**
      - Effects:
        - **Chat**
          - Text: "Incorrect !spin usage: !spin [amount]"
          - Whisper: $user
        - **Stop Effect Execution** _(Stop execution of these effects)_
          - Check "Bubble stop execution"
- **Update Currency**
   - Operation: Remove
   - Target: Single User ($user)
   - Amount: $arg[1] _(removes the given amount of currency the user wagered in the command)_
- **Custom Variable** _(Create a variable to store how many times user wins a spin)_
   - Name: $user-spin-wins _(uses $user to ensure this variable doesn't conflict with other users)_
   - Data: 0
- **Loop Effects** _(Loop 3 times for 3 spins)_
   - Set to loop _3_ times
   - Effects:
      - **Custom Variable** _(Store a random number between 1-100 in a variable)_
         - Name: $user-spin-check
         - Data: $randomNumber[1, 100]
      - **Conditional Effects** _(check results of random number)_
          - If:
            - **[Custom] $user-spin-check** is less than or equal to **33** _(1/3rd chance they win each spin)_
            - Effects:
              - **Custom Variable**
                - Name: $user-spin-wins
                - Data: $math[$customVariable[$user-spin-wins] + 1] _(adds 1 to the win counter)_
              - **Chat**
                - Text: "Spin: Hit!"
                - Whisper: $user
         - Otherwise _(spin wasnt successful)_
            - Effects:
              - **Chat**
                - Text: "Spin: Miss!"
                - Whisper: $user
       - **Delay** _(delay in between loops so it doesn't happen too fast, builds anticipation for the user)_
          - Duration: 2 _(seconds)_
- **Custom Variable** _(Calculate winnings)_
  - Name: $user-spin-winnings
  - Data: $math[$arg[1] * $customVariable[$user-spin-wins]] _(multiply the number of wins against the wager amount)_
- **Update Currency** _(Give winnings to user)_
   - Operation: Add 
   - Target: Single User ($user)
   - Amount: $customVariable[$user-spin-winnings]
- **Chat**
  - Text: "$user has won $commafy[$customVariable[$user-spin-winnings]] ($customVariable[$user-spin-wins]/3 spins hit)!"