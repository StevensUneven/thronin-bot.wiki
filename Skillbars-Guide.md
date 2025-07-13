***This video is outdated however still mostly accurate. See below for new UI with guides.***

Unlock the full potential of Thronin with our Skillbar Configuration tutorial! In this quick video, we'll show you how to set up your skills for seamless combat automation across all classes.

### **Getting Started**

- Open the **Skillbars** tab in Thronin.
- Configure the skills you want the bot to manage.

![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119531143/fcb2d01b72d5441d9c69fb674a0f6def/e30%3D/1.png?token-hash=mR9oi0rAJ6-EC9T5vu_WvJ2U5CUawKxbxXTwa-RerEE%3D&token-time=1753660800)

### **Key Options Explained**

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


### **How Thronin Uses Skills During Combat**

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

### **Use Pre-Built Builds**

There is currently 1 default builds that can be used. This was created before the expansion and is not the best build anymore. If you have one that works good, please share and i'll update the build list.

You can use this build by selecting it in the drop down menu on the Player tab. Click Apply Class and the settings below that will update.

**Bow / Staff**

![](https://prod-files-secure.s3.us-west-2.amazonaws.com/38caa625-07f2-4bed-8896-2932ba685e5a/af0f5bfc-a549-494a-ba14-fdf1df82eb89/image.png)

![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119531143/62cc1151a83949e5958f8d21d0ebfec0/eyJ3Ijo4MjB9/1.png?token-hash=IRqxK9Rb--vdpAbW8s7EC0mvZLUC3NyAXqvtH85pBe0%3D&token-time=1753660800)

![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119531143/b45a206d89a54fef9d37d2c65786a13f/e30%3D/1.png?token-hash=v4U1NW4AGpl3PQ_z15JlQluRbz5p1Sa1YLhyNMPaZXo%3D&token-time=1753660800)

![](https://c10.patreonusercontent.com/4/patreon-media/p/post/119531143/f235159ec3ba4805bc36046158998267/e30%3D/1.png?token-hash=0_IkkeAEnylwhfzBYUDhzQYy5um7q2UlXKYb3QkIrmE%3D&token-time=1753660800)