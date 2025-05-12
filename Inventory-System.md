# Inventory System

Owner: Ben Jenkins
Tags: Development

The Inventory system is based on scriptable objects, which allow each item to be universally referenced and edited. The inventory system is comprised of the InventoryManager, InventorySlots, PlayerInventorySlots, Shop, ShowInventory scripts, UpgradeManager, UpgradeSlot, and the UpgradeShop scripts. The scriptable objects used are Scrap and Upgrades

- InventoryManager
    
    The InventoryManager holds the contents of the player inventory, including items and currencies. It acts as a singleton, so other instances of it will be destroyed on Awake.
    
    - Variables
        
        s__Instance: the referenceable instance of the InventoryManager
        
        ScrapInInventory: the HashSet containing the contents of the inventory
        
        _ScrapInHolding: A list containing the names of all scrap added to the inventory
        
        _tonsks: total money amount
        
        DisplayName: text box displaying the name of the hovered item
        
        DisplayDescription: text box displaying the description of the hovered item
        
        DisplayCost: text box displaying the cost/sell price of an item
        
        DisplayPlayerAmount: text box displaying the amount of an item in the inventory
        
        TonskAmount: text box displaying the total currency
        
        CurrentSelected: currently hovered item in the inventory
        
        DisplaySprite: Image displaying the sprite of the hovered item
        
        Content: GameObject in the vertical scroll box holding all of the PlayerInventorySlots in the inventory
        
        NewSelected: observer used by the shop to change what is selected
        
        _PlayerHealth: Reference to the player’s health
        
        SingleArrow: Sprite for the single arrow sell hint
        
        DoubleArrow: Sprite for the double arrow sell hint
        
        ItemAdded: UnityEvent used by the quest system to check if the new item is needed for a quest
        
        scrapSOs: Array of scrap in inventory to be used for creating saves
        
    - Methods
        
        Awake(): destroys other instances of the InventoryManager and checks Content for all PlayerInventorySlots. Also subscribes to the event for player death and active scene chaneges
        
        GetTonsks(): accessory for the amount of currency in the inventory
        
        AddTonsks(int amount): adds amount to _tonsks
        
        SubtractTonsk(int amount): subtracts amount to _tonsks
        
        DisplayItem(Scrap scrap): uses the CurrentSelected scrap and adds its contents to the relevant display variables
        
        (bool, Scrap found) FindItemInList(Scrap scrap): searchs ScrapInInventory by comparing scrap and returns a tuple of (true, Scrap) if found or (false, null) if not found. Used by Add, Subtract, and Remove to/fromPlayerInventory
        
        (bool, Scrap found) FindItemInList(string name): searchs ScrapInInventory by comparing names of scrap and returns a tuple of (true, Scrap) if found or (false, null) if not found
        
        AddToPlayerInventory(Scrap scrap): Adds the scrap to the inventory, either by adding it to ScrapInInventory or adding one to the PlayerAmount of scrap if it is already in the inventory
        
        SubtractFromPlayerInventory(Scrap scrap): Subtracts the scrap from the inventory, either by subtracting one from the PlayerAmount of scrap or removing it from ScrapInInventory
        
        RemoveFromPlayerInventory(Scrap scrap): Removes scrap from ScrapInInventory and resets the PlayerInventorySlot that contained it
        
        ClearDisplay(): Clears the display board
        
        int ScrapValueInPlayerInventory(): returns the total value in currency of the inventory
        
        ActiveSceneChanged(Scene current, Scene loaded): Tracks when the scene changes and checks if there is a player ship. If so, saves a reference to the player health component. Also calls ClearHoldingList()
        
        AddToHoldingList(Scrap scrap): adds scrap to _ScrapInHolding
        
        ClearHoldingList(): Clears _ScrapInHolding
        
        RemoveHoldingFromHasSet(): Removes the contents of ScrapInHolding from the players inventory by RemoveFromPlayerInventory. It is called only if the player dies, and functions to remove all the scrap they collected from that day from their inventory
        
        SetSingleArrow(): Sets the sell hint to the single arrow
        
        SetDoubleArrow(): Sets the sell hint to the double arrow
        
- InventorySlots
    
    The script for the ShopInventorySlot, which displays scrap in any shop
    
    - Variables
        
        Scrap: The scrap the slot is holding
        
        Name: The text box displaying the scrap name
        
        Description: The text box displaying the scrap description
        
        Cost: The text box displaying the scrap cost
        
        Amount: The text box displaying the scrap shop amount
        
        Sprite: The image displaying the scrap sprite
        
        Tooltip: Old text box displaying the scrap description and cost. Not used now in favor of the inventory display board
        
    - Methods
        
        Start(): Checks if the scrap is null. If it is, turn off the Sprite and Amount to hide the inventory slot. If it's not empty, it fills the text boxes with the correct information from the Scrap
        
        Update(): constantly updates the Amount in case the scrap amount is increased or decreased
        
        UpdateScrap(Scrap scrap): replaces the current Scrap with scrap, and updates all of the variables accordingly
        
- PlayerInventorySlots
    
    The script for the PlayerInventorySlot, which displays scrap in the inventory
    
    - Variables
        
        Scrap: The scrap the slot is holding
        
        Name: The text box displaying the scrap name
        
        Description: The text box displaying the scrap description
        
        Cost: The text box displaying the scrap cost
        
        PlayerAmount: The text box displaying the scrap shop amount
        
        Sprite: The image displaying the scrap sprite
        
        Tooltip: Old text box displaying the scrap description and cost. Not used now in favor of the inventory display board
        
        InventoryManager: reference to the inventory manager in the scene
        
        AnimatedGO: Game object containing an animated sprite of contained scrap
        
        SpriteAnimator: Animator for the 2D animated sprite
        
        AnimatedSprite: Sprite renderer for the 2D animated sprite
        
    - Methods
        
        Start(): Checks if the scrap is null. If it is, turn off the Sprite and Amount to hide the inventory slot. If it's not empty, it fills the text boxes with the correct information from the Scrap. It also finds the InventoryManager in the scene
        
        Update(): constantly updates the Amount in case the scrap amount is increased or decreased
        
        UpdateScrap(Scrap scrap): replaces the current Scrap with scrap, and updates all of the variables accordingly
        
        DisplayScrap(): Sets this scrap to the one on the dispay board
        
- ShowInventory (Function has changed)
    
    Controls the on/off state of the inventory
    
    - Variables
        
        inventory: reference to the highest gameObject of the inventory in the scene
        
        isActive: Boolean tracking if the inventory is currently active or not
        
        pI: reference to the playerInventory prefab in the scene
        
    - Methods
        
        Start(): Sets the inventory to the state of isActive
        
        OnInventory(): Turns the inventory off if it's on, and on if it's off
        
- Shop
    
    Controls the inventory of each individual shop for NPCs. It is a subclass of the InventoryManager
    
    - Variables
        
        PlayerInventorySpot: controls where the player inventory appears in the shop window
        
        _pInventoryManager: reference to the InventoryManager singleton
        
        CurrentSelected: the currently hovered scrap; is used to determine what is about to be sold
        
        _playerInventory: reference to the Inventory gameObject
        
        _previousPISpot: vector 3 representing the previous spot that the inventory was on the canvas
        
        _previousPIScale: vector 3 representing the previous scale of the inventory
        
        _DBScale: vector 3 representing the previous scale of the display board
        
        _SIC: reference to the ShipInteriorCanvas, which is the highest level gameobject of the inventory
        
        _DB: reference to the display board
        
        _DBSH: reference to the display board’s sell hint game object
        
        ShopOwner: Enum for the owner of the shop
        
        _sellMult: a multiplier for the value of the scrap, based on if the NPC prefers the item
        
    - Methods
        
        Awake(): calls FindInventory(), and sets the _previousPISpot, _previousPIScale, and _DBScale to the current relevant vector 3s of the inventory before it is moved
        
        OnEnable(): Subscribes to the InventoryManager's NewSelected event to track what is about to be sold. Then, it sets the position and local scale of the inventory and display board to match the position and local scale of the shop window. Finally, it disables the non-necessary parts of the inventory so they don't appear on the canvas
        
        OnDisable(): Unsubscribes from NewSelected, and resets the position, scale, and/or active state of the inventory
        
        FindInventory(): Finds references for _pInventoryManager, _DB, _playerInventory, and _SIC from the scene, even as inactive gameobjects
        
        UpdateSelected(): using the NewSelected, updates the CurrentSelected scrap. Checks the CurrentSelected scrap’s ShopPreferenceList using CheckShopPrefList() and sets _sellMult and the sell hint arrow accordingly. 
        
        CheckShopPrefList(Scrap scrap): Checks the scraps ShopPreferenceList 
        
        Sold(): Used on a button, it calls the scrap SoldToShop to increase the ShopAmount and decrease the PlayerAmount, increases the inventory's currency amount, and calls RemoveFromPlayerInventory if the PlayerAmount of the scrap is equal to or less than zero
        
        AddToInventory(Scrap scrap): A variation of the InventoryManager's AddToInventory. It instead adds the scrap to the shop's Inventory Slots
        
- UpgradeManager
    
    The UpgradeManager holds all of the methods and references required to execute all upgrades. The methods are invoked from a string on the scriptable object and is executed when it is bought. Also functions as the inventory that the player can see all bought upgrades from.
    
    - Variables
        
        s_Instance: Singleton to reference the UpgradeManager from
        
        Upgrades: HashSet to contain all bought upgrades
        
        DisplayName: text box displaying the name of the hovered item
        
        DisplayDescription: text box displaying the description of the hovered item
        
        DisplayCost: text box displaying the cost/sell price of an item
        
        CurrentSelected: currently hovered item in the inventory
        
        DisplaySprite: Image displaying the sprite of the hovered item
        
        Content: GameObject in the vertical scroll box holding all of the Upgrades in the inventory
        
        PlayerBullet: A reference to the base gun’s projectile script 
        
        PlayerBulletPrefabs[]: Array of all bullet prefabs the player uses across the various guns
        
        NewBulletColor: Material to change the color of the player’s bullets
        
        ShipColor: Material to change the color of the script
        
        IsShipDashAcquired: bool for ship dash
        
    - Methods
        
        Awake: Creates the singleton
        
        DisplayItem(Upgrades Upgrade): Displays the upgrade on the display board
        
        ClearDisplay(): CLears the display board
        
        AddToUpgrades(Upgrades Upgrade): Adds the Upgrades to the Upgrades hashset 
        
        DamageUp: Sets the damage of Playerbullet to 10 and changes the color of all prefabs in PlayerBulletPrefabs[]
        
        EnableShipLaserColor: Enables the menu to change the ship laser color
        
        EnableShipColor: Enables the menu to change the ship color
        
        ChangeLaser Color: Changes the color of NewBulletColor
        
        ChangeShipColor: Changes the material of ShipColor and sends an event to ShipMovement to change the color of the ship
        
        EnableShipDash: Sets IsShipDashAcquired to true
        
- UpgradeSlot
    
    The slot that holds all Upgrades. Main difference between these and Inventory Slots is that these have an Enum to differentiate from a shop and a player Upgrade slot. Otherwise, they function identically
    
    - Variables
        
        Upgrade: Reference to the held Upgrade sOBJ
        
        Sprite: Sprite for the Upgrade
        
        BoughtSprite: Sprite to show the Upgrade has been bought from the shop
        
        SlotType: Enum for the type of slot; either Inventory or Slot
        
    - Methods
        
        Start(): Checks if the slot has an Upgrade, and updates the sprite and boughtsprite accordingly
        
        Update(): Checks if the Upgrade has been bought
        
        Bought(): Enables the bought sprite and makes the button on the slot non-interactable
        
        DisplayScrap(): Displays the Upgrade on the correct display board, either the inventory or shop boards
        
        UpdateUpgrade(Upgrades UpgradeNew): Updates the Upgrade of the slot to UpgradeNew
        
- UpgradeShop
    
    Acts similarly to a regular Shop. The only difference is that when bought, this script Invokes the correct method to execute the upgrade into the game
    
    - Variables
        
        DisplayName: text box displaying the name of the hovered item
        
        DisplayDescription: text box displaying the description of the hovered item
        
        DisplayCost: text box displaying the cost/sell price of an item
        
        CurrentSelected: currently hovered item in the inventory
        
        DisplaySprite: Image displaying the sprite of the hovered item
        
        LastSlot: The last UpgradeSlot that was interacted with
        
        s_Instance: Public singleton for the UpgradeShop
        
        s_Manager: Reference to the UpgradeManager
        
        s_InventoryManager: Reference to the InventoryManager
        
    - Methods
        
        Awake(): Ensures this is a singleton and calls FindUpgradeManager()
        
        FindUpgradeManager(): Finds the UpgradeManager and InventoryManager in the scene and saves their reference. (Trying to access them by their singleton doesn’t always work if the gameobjects are disabled in the scene)
        
        DisplayItem(Upgrades Upgrade, UPgradeSlot US): Displays the Upgrade on the display board and updates LastSlot with US
        
        ClearDisplay(): Clears the display board
        
        BoughtUpgrade(): Checks if the player has selected an upgrade and has the correct amount of money for it. If true, it adds the upgrade to the inventory, sets the Upgrade as acquired, and invokes the method on the Upgrade
        
- Scrap
    
    This is the scriptable object for all of the items the player can encounter in the game. All items found from scrap portals, floating around in space, or acquried through/for quests. All but the quest items can be sold in the Shop to get more Tonsks.
    
    - Variables
        
        Name: The name of the scrap
        
        Description: short description of the scrap
        
        Artwork: Scrap sprite
        
        Cost: The cost, in Tonsks, of the scrap. 
        
        PlayerAmount: The amount in the player’s inventory
        
        ShopAmount: The amount in the shop’s inventory
        
        IsLargeScrap: bool for if the scrap counts for the Large Scrap quest
        
        CountByPickup: bool for if this scrap should contribute to any pickup quests
        
        ShopPreferenceList<>: List of shop preferences
        
        SpriteRenderedObject: Game object containing the animated sprite of the scrap
        
        ShopPreference: Enums for each NPC (Nobody, Manager, Otto, Adanna, Adder, MirAi, Scotoplanes)
        
        ShopAmountLiked: Enums for how much an NPC likes the scrap (Normal, Likes, ReallyLikes)
        
        ShopPreferenceList: Class containing a ShopPreference and ShopAmountLiked. Creates a list of each NPC’s relation to the scrap so its multiplier cna be determined when it’s sold
        
    - Methods
        
        SoldToShop(): Adds 1 to ShopAmount and subtracts one from PlayerAmount
        
        BoughtByPlayer(): Subtracts 1 from ShopAmount and adds one to PlayerAmount
        
        Awake(): In the Editor only, subscribes ModeChaged to the whenever the playModeState is changed
        
        ModeChanged(): In the Editor only, when the playmode state is changed to ExitingPlayMode, it resets the PlayerAmount and ShopAmount to 0.
        
- Upgrades
    
    This is the scriptable object for all of the upgrades the player can buy in the game.
    
    - Variables
        
        Name: The name of the scrap
        
        InvokeMethod: The name of the method to be invoked in UpgradeManager
        
        Description: short description of the scrap
        
        Artwork: Scrap sprite
        
        Cost: The cost, in Tonsks, of the scrap. 
        
        Acquried: bool for if the upgrade has been bought
        
        SpriteRenderedObject: Game object containing the animated sprite of the scrap
        
    - Methods
        
        IsAcquired(): Sets Acquired to true
        
        Awake(): In the Editor only, subscribes ModeChaged to the whenever the playModeState is changed
        
        ModeChanged(): In the Editor only, when the playmode state is changed to ExitingPlayMode, it resets Acquired to false.
        

# Implementing a Shop

Adding a new shop is fairly straightforward. Add the shop prefab to the scene in a menu attached to the dialogue system (reference the dialogue system guide for help with that). Then, move the ShopSlots game object to where you want them to appear in the menu, and do the same for the PlayerInventorySpots. The Shop script will automatically find the PlayerInventory if it is in the scene and adjust it to appear with the correct menus. Make sure the sell button on the UI is correctly set to call the Shop.sold() method. Finally, set the ShopOwner to the appropriate NPC.