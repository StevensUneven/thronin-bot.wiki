## **Getting Started**

- Open the **Skillbars** tab in Thronin.
- Configure the skills you want the bot to manage.

    ![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/thronin-ui-2-player-tab.png)

## **Key Options Explained**

- **Monitored**:

    Check this box for any skill you want Thronin to control.

    - Example: Leave skills like *Flash Wave* unchecked if you prefer manual control for precise timing.
- **Type**:
    - Combat - Use this for standard combat skills.
    - Health Recovery - Use this for skills that recover your health such as Healing Touch or Nature's Blessing. This skill type will be excluded from the combat rotation. This skill type will be excluded from the combat rotation and only used when Health is below the value defined in **Percent to use Health Recovery Skills**.
    - Mana Recovery - Use this for skills that recover your mana such as Inner Peace or Thunder's Blessing. This skill type will be excluded from the combat rotation and only used when Mana is below the value defined in **Percent to use Mana Recovery Skills**.
- **Repetitions**:

    Define how many times the bot should use a skill in one activation.

    - Example: For skills like S*trafing* that reset cooldowns instantly, set this value higher to ensure full use of the skill.
- **Casting**:

    This will cause the bot to hold down the button rather than clicking. Once the button is held down it will monitor the casting bar that appears and release when it becomes full. If the casting bar is not visible it will release the button after 1 second.


## **How Thronin Uses Skills During Combat**

- **Building a Skill List**:
    - The bot gathers all skills marked as "Monitored" excluding health and mana recovery skills.
    - Skills on cooldown are also skipped.
- **Skill Rotation**:
    - Thronin rotates through skills in the list during combat.
    - The bot pauses rotation when:
        - Blocking is needed.
        - Line of sight is lost.
        - The target dies.
- **Health Recovery and Mana Recovery skills:**
    - These skill types will be excluded from the combat rotation and only used when Health or Mana is below the value defined by the player in **Percent to use Health Recovery Skills** or **Percent to use Mana Recovery Skills**.

## **Use Pre-Built Builds**

There is currently 1 default builds that can be used. This was created before the expansion and is not the best build anymore. If you have one that works good, please share and i'll update the build list.

You can use this build by selecting it in the drop down menu on the Player tab. Click Apply Class and the settings below that will update.

### **Bow / Staff**

![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-bow-staff-skillbar.png)

![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-bow-staff-longbow.png)

![](https://raw.githubusercontent.com/wiki/StevensUneven/thronin-bot/.assets/tnl-bow-staff-staff.png)