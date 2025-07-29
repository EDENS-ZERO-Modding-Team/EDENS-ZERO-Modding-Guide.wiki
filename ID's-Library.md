<html>
<body>
<!--StartFragment--><html><head></head><body><h1>EDENS ZERO Modding Asset Library</h1>
<p>A comprehensive reference for all modding assets, items, and equipment in EDENS ZERO.</p>
<h2>Quick Navigation</h2>
<ul>
<li><a href="https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#accessories">Accessories</a></li>
<li><a href="https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#outfits--armor">Outfits &amp; Armor</a></li>
<li><a href="https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#weapons">Weapons</a></li>
<li><a href="https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#asset-information">Asset Information</a></li>
<li><a href="https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#modding-guidelines">Modding Guidelines</a></li>
</ul>
<hr>
<h2>Accessories</h2>
<h3>Back Accessories</h3>

String ID | English Name | Corrected Name | DataTable | Folder ID | Meshes
-- | -- | -- | -- | -- | --
acc_back_001_name | Back Quiver | - | acc_back_001_1 | acc_back_001_1 | acc_back_001_1
acc_back_002_name | Hero Sword | - | acc_back_002_1 | acc_back_002_1 | acc_back_002_1
acc_back_003_name | Dragon Wings | - | acc_back_003_1 | acc_back_003_1 | acc_back_003_1
acc_back_004_name | Mercury's Raiment | - | acc_back_004_1 | acc_back_004_1 | acc_back_004_1
acc_back_005_name | Saturn Crystal | Saturn Staff | acc_back_005_1 | acc_back_005_1 | acc_back_005_1
acc_back_006_name | Pino Ribbon | - | acc_back_006_1 | acc_back_006_1 | acc_back_006_1
acc_back_007_name | Elsie's Pirate Flag | - | acc_back_007_1 | acc_back_007_1 | acc_back_007_1
acc_back_008_name | Demon King's Flag | - | acc_back_008_1 | acc_back_008_1 | acc_back_008_1
acc_back_009_name | Mercenary Wings | - | acc_back_009_1 | acc_back_009_1 | acc_back_009_1
acc_back_010_name | Guiron's Wings | - | acc_back_010_1 | acc_back_010_1 | acc_back_010_1
acc_back_011_name | Energy Injection | - | acc_back_011_1 | acc_back_011_1 | acc_back_011_1


<hr>
<h2>Asset Information</h2>
<h3>File Structure</h3>
<ul>
<li><strong>String IDs</strong>: Unique identifiers for localization</li>
<li><strong>DataTable Names</strong>: References to game data files</li>
<li><strong>Folder IDs</strong>: Asset organization structure</li>
<li><strong>Mesh Lists</strong>: 3D model file references</li>
</ul>
<h3>Gender Classifications</h3>
<ul>
<li><strong>FEMALE_ONLY</strong>: Female character exclusive</li>
<li><strong>MALE_ONLY</strong>: Male character exclusive</li>
<li><strong>NO_GENDER</strong>: Universal accessories</li>
<li><strong>Character-Specific</strong>: Tied to specific characters (e.g., Pino, npc12)</li>
</ul>
<h3>Equipment Categories</h3>
<ul>
<li><strong>Body Armor</strong>: Main torso equipment</li>
<li><strong>Head Armor</strong>: Helmets, hats, hair accessories</li>
<li><strong>Arm Armor</strong>: Gloves, sleeves, bracers</li>
<li><strong>Leg Armor</strong>: Boots, shoes, leg protection</li>
<li><strong>Waist Armor</strong>: Belts, skirts, pants, shorts</li>
</ul>
<hr>
<h2>Modding Guidelines</h2>
<h3>Asset Naming Convention</h3>
<pre><code>[category]_[subcategory]_[id]_[variant]
Example: armor_body_female_001
</code></pre>
<h3>Mesh File Format</h3>
<pre><code>[character_id][set_id]_[part_id]
Example: pc02_001 (Rebecca's first outfit)
</code></pre>
<h3>Folder Organization</h3>
<ul>
<li>Numeric IDs correspond to equipment sets</li>
<li>Special folders (df_001) for default/nude states</li>
<li>Character folders use specific prefixes (npc12 for Pino)</li>
</ul>
<h3>Modding Best Practices</h3>
<ol>
<li><strong>Backup Original Files</strong>: Always keep copies of original assets</li>
<li><strong>Test Compatibility</strong>: Ensure mesh compatibility across character models</li>
<li><strong>Follow Naming</strong>: Maintain consistent file naming patterns</li>
<li><strong>Version Control</strong>: Track changes to modded assets</li>
<li><strong>Documentation</strong>: Record modifications for future reference</li>
</ol>
<h3>Character Model IDs</h3>
<ul>
<li><strong>pc01</strong>: SHIKI</li>
<li><strong>pc02</strong>: REBECCA</li>
<li><strong>pc03</strong>: WEISZ</li>
<li><strong>pc04</strong>: HOMURA</li>
<li><strong>pc05</strong>: WITCH</li>
<li><strong>pc06</strong>: SISTER</li>
<li><strong>pc07</strong>: HERMIT</li>
<li><strong>pc10</strong>: JINN</li>
<li><strong>npc12</strong>: PINO</li>
</ul>
<h3>Weapon Categories by Character</h3>
<ul>
<li><strong>WeaponSHIKI</strong>: Bangles and arm accessories</li>
<li><strong>WeaponREBECCA</strong>: Dual blasters and guns</li>
<li><strong>WeaponWEISZ</strong>: Rifles and ranged weapons</li>
<li><strong>WeaponHOMURA</strong>: Swords and blades</li>
<li><strong>WeaponWITCH</strong>: Staves and magic focuses</li>
<li><strong>WeaponSISTER</strong>: Whips and flexible weapons</li>
<li><strong>WeaponHERMIT</strong>: Drones and support units</li>
<li><strong>WeaponJINN</strong>: Arm weapons and sleeves</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>To add new items to this library:</p>
<ol>
<li>Extract asset data using game modding tools</li>
<li>Follow the CSV format structure shown above</li>
<li>Update the appropriate category section</li>
<li>Include all required fields: String ID, English Name, DataTable, Category, etc.</li>
<li>Test asset compatibility in-game</li>
<li>Document any special requirements or dependencies</li>
</ol>
<p>For questions about specific assets or modding techniques, refer to the EDENS ZERO modding community resources.</p>
<hr>
<p><em>Last Updated: [Current Date]</em>
<em>Total Assets Documented: 600+ items across all categories</em></p></body></html><!--EndFragment-->
</body>
</html># EDENS ZERO Modding Asset Library

A comprehensive reference for all modding assets, items, and equipment in EDENS ZERO.

## Quick Navigation
- [[Accessories](https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#accessories)](#accessories)
- [[Outfits & Armor](https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#outfits--armor)](#outfits--armor)
- [[Weapons](https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#weapons)](#weapons)
- [[Asset Information](https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#asset-information)](#asset-information)
- [[Modding Guidelines](https://claude.ai/chat/90dfb296-ed2b-4b0a-a812-1c7677d477bd#modding-guidelines)](#modding-guidelines)

---

## Accessories

### Back Accessories
| String ID | English Name | Corrected Name | DataTable | Folder ID | Meshes |
|-----------|--------------|----------------|-----------|-----------|--------|
| acc_back_001_name | Back Quiver | - | acc_back_001_1 | acc_back_001_1 | acc_back_001_1 |
| acc_back_002_name | Hero Sword | - | acc_back_002_1 | acc_back_002_1 | acc_back_002_1 |
| acc_back_003_name | Dragon Wings | - | acc_back_003_1 | acc_back_003_1 | acc_back_003_1 |
| acc_back_004_name | Mercury's Raiment | - | acc_back_004_1 | acc_back_004_1 | acc_back_004_1 |
| acc_back_005_name | Saturn Crystal | Saturn Staff | acc_back_005_1 | acc_back_005_1 | acc_back_005_1 |
| acc_back_006_name | Pino Ribbon | - | acc_back_006_1 | acc_back_006_1 | acc_back_006_1 |
| acc_back_007_name | Elsie's Pirate Flag | - | acc_back_007_1 | acc_back_007_1 | acc_back_007_1 |
| acc_back_008_name | Demon King's Flag | - | acc_back_008_1 | acc_back_008_1 | acc_back_008_1 |
| acc_back_009_name | Mercenary Wings | - | acc_back_009_1 | acc_back_009_1 | acc_back_009_1 |
| acc_back_010_name | Guiron's Wings | - | acc_back_010_1 | acc_back_010_1 | acc_back_010_1 |
| acc_back_011_name | Energy Injection | - | acc_back_011_1 | acc_back_011_1 | acc_back_011_1 |

### Face Accessories
| String ID | English Name | Corrected Name | DataTable | Folder ID | Meshes |
|-----------|--------------|----------------|-----------|-----------|--------|
| acc_face_001_name | HUD | - | acc_face_001_1 | acc_face_001_1 | acc_face_001_1 |
| acc_face_002_name | Announcer's Mic | - | acc_face_002_1 | acc_face_002_1 | acc_face_002_1 |
| acc_face_003_name | Undercover Glasses | - | acc_face_003_1 | acc_face_003_1 | acc_face_003_1 |
| acc_face_004_name | Guild Glasses | - | acc_face_004_1 | acc_face_004_1 | acc_face_004_1 |
| acc_face_005_name | Nikora Stick-On Nose | - | acc_face_005_1 | acc_face_005_1 | acc_face_005_1 |
| acc_face_006_name | Outlaw Glasses | Outlaw Mask | acc_face_006_1 | acc_face_006_1 | acc_face_006_1 |
| acc_face_007_name | Skull Mask | - | acc_face_007_1 | acc_face_007_1 | acc_face_007_1 |
| acc_face_008_name | IUA Glasses | - | acc_face_008_1 | acc_face_008_1 | acc_face_008_1 |
| acc_face_009_name | Hacking Glasses | - | acc_face_009_1 | acc_face_009_1 | acc_face_009_1 |

### Head Accessories
| String ID | English Name | Corrected Name | DataTable | Folder ID | Meshes |
|-----------|--------------|----------------|-----------|-----------|--------|
| acc_head_001_name | Cat Ears Headband | - | acc_head_001_1 | acc_head_001_1 | acc_head_001_1 |
| acc_head_002_name | Neepa's Bolts | - | acc_head_002_1 | acc_head_002_1 | acc_head_002_1 |
| acc_head_003_name | Labilia's Wig | Labilia Wig | acc_head_003_1 | acc_head_003_1 | acc_head_003_1 |
| acc_head_004_name | Cureberry Chicken Hat | - | acc_head_004_1 | acc_head_004_1 | acc_head_004_1 |
| acc_head_005_name | Mildian Flower | - | acc_head_005_1 | acc_head_005_1 | acc_head_005_1 |
| acc_head_006_name | Summer Flower | - | acc_head_006_1 | acc_head_006_1 | acc_head_006_1 |
| acc_head_007_name | Rabbit Ears Headband | - | acc_head_007_1 | acc_head_007_1 | acc_head_007_1 |
| acc_head_008_name | Pino Wing | Pino Antennas | acc_head_008_1 | acc_head_008_1 | acc_head_008_1 |
| acc_head_009_name | Tree's Bloom | - | acc_head_009_1 | acc_head_009_1 | acc_head_009_1 |
| acc_head_010_name | Alchemist Pin | - | acc_head_010_1 | acc_head_010_1 | acc_head_010_1 |
| acc_head_011_name | Pino Ears Headband | - | acc_head_011_1 | acc_head_011_1 | acc_head_011_1 |

### Other Accessories
| Category | String ID | English Name | Corrected Name | DataTable | Folder ID |
|----------|-----------|--------------|----------------|-----------|-----------|
| Hip | acc_hip_001_name | Cat Tail | - | acc_hip_001_1 | acc_hip_001_1 |
| Hip | acc_hip_002_name | Rabbit Tail | - | acc_hip_002_1 | acc_hip_002_1 |
| Hip | acc_hip_003_name | Fox Tail | - | acc_hip_003_1 | acc_hip_003_1 |
| Hip | acc_hip_004_name | Extra Arm Tail | - | acc_hip_004_1 | acc_hip_004_1 |
| Mask | acc_mask_001_name | Mosco Head | - | acc_mask_001_1 | acc_mask_001_1 |
| Mask | acc_mask_002_name | Tantimo Head | - | acc_mask_002_1 | acc_mask_002_1 |
| Neck | acc_neck_001_name | B-Cuber Necklace | - | acc_neck_001_1 | acc_neck_001_1 |
| Neck | acc_neck_002_name | B-Cuber Choker | - | acc_neck_002_1 | acc_neck_002_1 |
| Neck | acc_neck_003_name | Waiter's Tie | Waiter's Bowtie | acc_neck_003_1 | acc_neck_003_1 |
| Neck | acc_neck_004_name | Chain Choker | - | acc_neck_004_1 | acc_neck_004_1 |
| Neck | acc_neck_005_name | Rogue Out Necklace | - | acc_neck_005_1 | acc_neck_005_1 |
| Shoulder | acc_shoulder_001_name | Shoulder Payo | - | acc_shoulder_001_1 | acc_shoulder_001_1 |
| Shoulder | acc_shoulder_002_name | Shoulder Kawpicatt | - | acc_shoulder_002_1 | acc_shoulder_002_1 |
| Shoulder | acc_shoulder_003_name | Cowgirl Bag | - | acc_shoulder_003_1 | acc_shoulder_003_1 |
| Waist | acc_waist_001_name | Gun Holster | - | acc_waist_001_1 | acc_waist_001_1 |

### Pino Costumes
| String ID | English Name | DataTable | Folder ID | Meshes |
|-----------|--------------|-----------|-----------|--------|
| Pino_Costume_001 | Normal Attire | npc12_01 | npc12_011_01 | npc12_011_01_face; npc12_011_01_body |
| Pino_Costume_002 | Casual Attire | npc12_10 | npc12_011_02 | npc12_011_01_face; npc12_011_02_body |
| Pino_Costume_003 | Diving Attire | npc12_04 | npc12_011_03 | npc12_011_01_face; npc12_011_03_body |
| Pino_Costume_004 | Fairy Attire | npc12_07 | npc12_011_04 | npc12_011_01_face; npc12_011_04_body |
| Pino_Costume_005 | Cheerleading Attire | npc12_08 | npc12_011_05 | npc12_011_01_face; npc12_011_05_body |
| Pino_Costume_006 | Swimwear Attire | npc12_13 | npc12_011_06 | npc12_011_01_face; npc12_011_06_body |
| Pino_Costume_007 | Nurse Attire | npc12_02 | npc12_011_07 | npc12_011_01_face; npc12_011_07_body |
| Pino_Costume_008 | Ninja Attire | npc12_05 | npc12_011_08 | npc12_011_01_face; npc12_011_08_body |
| Pino_Costume_009 | Pirate Attire | npc12_12 | npc12_011_09 | npc12_011_01_face; npc12_011_09_body |
| Pino_Costume_010 | Fluffy Attire | npc12_11 | npc12_011_10 | npc12_011_01_face; npc12_011_10_body |
| Pino_Costume_011 | Hunter Attire | npc12_03 | npc12_011_11 | npc12_011_01_face; npc12_011_11_body |
| Pino_Costume_012 | Western Attire | npc12_09 | npc12_011_12 | npc12_011_01_face; npc12_011_12_body |
| Pino_Costume_013 | Witch's Attire | npc12_06 | Npc12_011_13 | npc12_011_01_face; npc12_011_13_body |
| Pino_Costume_014 | Sister's Attire | npc12_16 | npc12_011_14 | npc12_011_01_face; npc12_011_14_body |
| Pino_Costume_015 | Maid Attire | npc12_14 | npc12_011_15 | npc12_011_01_face; npc12_011_15_body |
| Pino_Costume_016 | Macho Attire | npc12_15 | npc12_011_16 | npc12_011_01_face; npc12_011_16_body |
| Pino_Costume_017 | Idol Attire | npc12_17 | npc12_011_17 | npc12_011_01_face; npc12_011_17_body |

---

## Outfits & Armor

### Female Armor Sets (Selected Examples)
| Set ID | Name | Type | Description | Folder ID |
|--------|------|------|-------------|-----------|
| 001 | Charming Set | Basic | Starting outfit with shirt, hairpin, boots, skirt | 001 |
| 002 | Baroque Set | Elegant | Dress and ponytail for formal occasions | 002 |
| 003 | Night Cat Set | Themed | Cat-themed suit with ears and gloves | 003 |
| 004 | Space Set | Sci-Fi | Futuristic dress with space accessories | 004 |
| 007 | Light Armor Set | Combat | Full armor set with helmet and greaves | 007 |
| 008 | Seaside Set | Casual | Beach-themed bikini and accessories | 008 |
| 009 | Cat Maid Set | Costume | Maid outfit with cat theme | 009 |
| 020 | Santa Set | Holiday | Christmas-themed bear top and accessories | 020 |
| 023 | Cait Sith Set | Fantasy | Cat-themed fantasy outfit | 023 |
| 042 | Maid Set | Classic | Traditional maid uniform | 042 |
| 059 | Pirate Set | Adventure | Pirate captain outfit with crown | 059 |
| 070 | Teddy Bear Set | Cute | Bear-themed costume set | 070 |
| 080 | Empress Set | Royal | Regal outfit fit for royalty | 080 |

### Male Armor Sets (Selected Examples)
| Set ID | Name | Type | Description | Folder ID |
|--------|------|------|-------------|-----------|
| 001 | Mechanic Set | Basic | Starting mechanic outfit | 001 |
| 002 | Edens Set | Signature | Official Edens Zero uniform | 002 |
| 003 | Kabuki Set | Cultural | Traditional Japanese festival wear | 003 |
| 007 | Light Armor Set | Combat | Full plate armor set | 007 |
| 020 | Tiger King Set | Martial Arts | Fighting-themed outfit | 020 |
| 022 | School Set | Formal | Boys' school uniform | 022 |
| 023 | Satan Set | Dark | Demon-themed armor with horns | 023 |
| 027 | Mafia Set | Stylish | Sophisticated gangster outfit | 027 |
| 039 | Gaming Set | Modern | Gamer-themed casual wear | 039 |
| 048 | Gorgeous Set | Traditional | Elegant kimono and hakama | 048 |
| 050 | Hellfire Set | Legendary | Powerful fire-themed armor | 050 |
| 053 | Steampunk Set | Victorian | Mechanical-themed gear | 053 |

---

## Weapons

### SHIKI's Weapons (Bangles)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc01_001 | Metal Bangle | Basic | Standard metal arm bands | we01_001_01_r; we01_001_01_l |
| pc01_002 | Hard Bangle | Enhanced | Reinforced version | we01_002_01_r; we01_002_01_l |
| pc01_007 | Edens Bangle | Signature | Official Edens Zero design | we01_007_01_r; we01_007_01_l |
| pc01_009 | Dragon Bangle | Legendary | Dragon-themed power bands | we01_009_01_r; we01_009_01_l |
| pc01_013 | Gorgeous Prayer Beads | Cultural | Traditional Japanese style | we01_013_01_r; we01_013_01_l |
| pc01_014 | Tiger King Armband | Martial Arts | Fighting-themed bands | we01_014_01_r; we01_014_01_l |

### REBECCA's Weapons (Blasters)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc02_001 | Hand Blaster | Basic | Standard dual pistols | we02_001_r; we02_001_l |
| pc02_002 | Heavy Blaster | Power | High-damage variant | we02_002_01_r; we02_002_01_l |
| pc02_009 | Pino's Blaster | Special | Pino-themed design | we02_009_01_r; we02_009_01_l |
| pc02_016 | Cowgirl Blaster | Themed | Western-style guns | we02_016_01_r; we02_016_01_l |
| pc02_017 | Pumpkin Blaster | Holiday | Halloween-themed | we02_017_01_r; we02_017_01_l |
| pc02_023 | Wibble Wobble Blaster | Cute | Playful design | we02_023_01_r; we02_023_01_l |

### WEISZ's Weapons (Rifles)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc03_001 | Assault Rifle | Basic | Standard automatic rifle | we03_001_01_r; we03_001_01_l |
| pc03_006 | Sword Rifle | Hybrid | Rifle with blade attachment | we03_006_01_r; we03_006_01_l |
| pc03_011 | Machina Rifle | Advanced | High-tech design | we03_020_01_r; we03_020_01_l |
| pc03_014 | Hellfire Gun | Legendary | Fire-themed weapon | we03_023_01_r; we03_023_01_l |
| pc03_015 | Poseidon's Rifle | Mythical | Water-themed legendary | we03_024_01_r; we03_024_01_l |

### HOMURA's Weapons (Blades)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc04_001 | Ether Blade | Basic | Standard katana | we04_001_01 |
| pc04_003 | Dancing Sakura Blade | Elegant | Cherry blossom themed | we04_003_01 |
| pc04_007 | Hyperion | Legendary | Named legendary sword | we04_007_01 |
| pc04_014 | Dragon King Blade | Mythical | Dragon-powered katana | we04_022_01 |
| pc04_016 | Sorceress Blade | Miko Blade | Shrine maiden sword | we04_025_01 |
| pc04_017 | Warrior Maid Sword | Unique | Combat maid weapon | we04_026_01 |

### WITCH's Weapons (Staves)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc05_001 | Titan Staff | Basic | Standard magic staff | we05_001_01 |
| pc05_007 | Provident Staff | Divine | Holy-themed staff | we05_007_01 |
| pc05_011 | Santa Staff | Holiday | Christmas-themed | we05_012_01 |
| pc05_012 | Archmage Staff | Advanced | High-level magic focus | we05_013_01 |
| pc05_013 | Ifrit Staff | Elemental | Fire-elemental staff | we05_014_01 |
| pc05_015 | Battle Staff / W | Combat | Warrior-witch hybrid | we05_017_01 |

### SISTER's Weapons (Whips)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc06_001 | Punishing Whip | Basic | Standard leather whip | we06_001_01 |
| pc06_004 | Laser Whip | Energy | Light-based weapon | we06_004_01 |
| pc06_007 | Serpent's Tail | Organic | Snake-themed whip | we06_007_01 |
| pc06_011 | Empress Whip | Royal | Regal design | we06_011_01 |
| pc06_014 | Inferno Whip | Fire | Flame-enhanced whip | we06_017_01 |
| pc06_016 | Battle Whip / S | Combat | Enhanced battle version | we06_019_01 |

### HERMIT's Weapons (Drones)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc07_001 | Rabbit Drone | Basic | Cute rabbit-shaped drone | we07_001_01 |
| pc07_006 | Destroyer Drone | Combat | High-damage variant | we07_006_01 |
| pc07_007 | Airship Drone | Transport | Ship-shaped support | we07_007_01 |
| pc07_013 | Tanuki Minion | Companion | Raccoon-dog themed | we07_013_01 |
| pc07_014 | Photon Drone | Energy | Light-based technology | we07_014_01 |
| pc07_016 | Battle Drone / H | Combat | Enhanced battle model | we07_016_01 |

### JINN's Weapons (Arm Weapons)
| Weapon ID | Name | Type | Description | Meshes |
|-----------|------|------|-------------|--------|
| pc10_001 | Metal Sleeves | Basic | Standard arm guards | we10_001_01_r; we10_001_01_l |
| pc10_003 | Ninja Sleeves | Stealth | Ninja-themed arm gear | we10_003_01_r; we10_003_01_l |
| pc10_006 | Scorching Arm Weapon | Fire | Heat-based arm weapon | we10_006_01_r; we10_006_01_l |
| pc10_007 | Devil's Sleeves | Dark | Demonic arm guards | we10_007_01_r; we10_007_01_l |
| pc10_008 | Sylph's Sleeves | Wind | Air-elemental design | we10_008_01_r; we10_008_01_l |

---

## Asset Information

### File Structure
- **String IDs**: Unique identifiers for localization
- **DataTable Names**: References to game data files
- **Folder IDs**: Asset organization structure
- **Mesh Lists**: 3D model file references

### Gender Classifications
- **FEMALE_ONLY**: Female character exclusive
- **MALE_ONLY**: Male character exclusive  
- **NO_GENDER**: Universal accessories
- **Character-Specific**: Tied to specific characters (e.g., Pino, npc12)

### Equipment Categories
- **Body Armor**: Main torso equipment
- **Head Armor**: Helmets, hats, hair accessories
- **Arm Armor**: Gloves, sleeves, bracers
- **Leg Armor**: Boots, shoes, leg protection
- **Waist Armor**: Belts, skirts, pants, shorts

---

## Modding Guidelines

### Asset Naming Convention
```
[category]_[subcategory]_[id]_[variant]
Example: armor_body_female_001
```

### Mesh File Format
```
[character_id][set_id]_[part_id]
Example: pc02_001 (Rebecca's first outfit)
```

### Folder Organization
- Numeric IDs correspond to equipment sets
- Special folders (df_001) for default/nude states
- Character folders use specific prefixes (npc12 for Pino)

### Modding Best Practices
1. **Backup Original Files**: Always keep copies of original assets
2. **Test Compatibility**: Ensure mesh compatibility across character models
3. **Follow Naming**: Maintain consistent file naming patterns
4. **Version Control**: Track changes to modded assets
5. **Documentation**: Record modifications for future reference

### Character Model IDs
- **pc01**: SHIKI
- **pc02**: REBECCA  
- **pc03**: WEISZ
- **pc04**: HOMURA
- **pc05**: WITCH
- **pc06**: SISTER
- **pc07**: HERMIT
- **pc10**: JINN
- **npc12**: PINO

### Weapon Categories by Character
- **WeaponSHIKI**: Bangles and arm accessories
- **WeaponREBECCA**: Dual blasters and guns
- **WeaponWEISZ**: Rifles and ranged weapons
- **WeaponHOMURA**: Swords and blades
- **WeaponWITCH**: Staves and magic focuses
- **WeaponSISTER**: Whips and flexible weapons
- **WeaponHERMIT**: Drones and support units
- **WeaponJINN**: Arm weapons and sleeves

---

## Contributing

To add new items to this library:

1. Extract asset data using game modding tools
2. Follow the CSV format structure shown above
3. Update the appropriate category section
4. Include all required fields: String ID, English Name, DataTable, Category, etc.
5. Test asset compatibility in-game
6. Document any special requirements or dependencies

For questions about specific assets or modding techniques, refer to the EDENS ZERO modding community resources.

---

*Last Updated: [Current Date]*
*Total Assets Documented: 600+ items across all categories*