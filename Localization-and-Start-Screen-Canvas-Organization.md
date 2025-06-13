# Support for Multiple Languages

In order to add support for English, Spanish, and other languages, localization package by Unity is used to organize the project. The starting screen for the users are completely organized in this way, with support for English and Spanish. To add more support for other languages, there will be more revisions than adding entries to the table.

To add more questions, including other translated variants, go into the Unity project. Go to Window > Asset Management > Localization Tables and navigate to the HEXAD string table collection. Add the new key, which should be the id of the question, and then include all the supported language translations. By doing so, the questionnaire on the start screen for new users will see these new questions without needing extra code revisions and updates.

After adding new entries, make sure to update the build. Go to Window > Asset Management > Addressables > Groups. Navigate to the top right tab called _Build_ and choose _Update a previous build_. If there are any errors, resolve them.

Similarly since the texts on the start screen scenes are also organized this way, follow the same steps detailed above and choose the correct _start screen_ string table to modify a text.

# [Canvas Organization](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Canvas_Diagram.drawio&dark=auto#R%3Cmxfile%3E%3Cdiagram%20name%3D%22Page-1%22%20id%3D%22rmwY_PCQXu-bUOU1qhfO%22%3E5Vtbd5s4EP41fmyOuOPHJE7anpNe9ri77T71yCAbtRhRIew4v351AxuEc2jXmLh9MoyEEN%2FMfJoZyRPndv34msI8eUdilE5sED9OnNnEtq0Q2PxHSHZKMg0sJVhRHOtOe8EcPyEtBFpa4hgVjY6MkJThvCmMSJahiDVkkFKybXZbkrT51hyukCGYRzA1pZ9xzBIlDT2wl79BeJVUb7aAblnDqrMWFAmMyfZA5NxNnFtKCFNX68dblArwKlzUc%2FdHWuuJUZSxPg94rxabp8XXNaGFlVjp03eG4StfjbKBaak%2FWE%2BW7SoEUMwB0beEsoSsSAbTu730hpIyi5F4DeB3%2Bz4PhORcaHHhN8TYTmsXloxwUcLWqW5V7xQvOvptWlSQkkbomQ%2BqbATSFWLP9PNqDXDTRWSNGN3x5yhKIcOb5jygtqFV3W8PM7%2FQSP8E6paB%2BvWClEzMO8GF%2BHJKvglrbuuiifQ2wQzNcygB2XL%2F60J1gyhDj8%2FjauKgH7Cn2ni191qup%2B63e1%2BwKgNPDvzABwNBZ3cYrJ%2Fyt94sScYaaPk%2FSlI1vCqk7V3zDg7IHyU6VTu%2FWonfW5htoED%2FA13BDD9xQyBZNTqfrHqB6mtohmPMmvDDFK8yfh1xrBHlAqEJzJnlWjescRwr%2F0F8dnAhhxJ6zQnOmATOu5l4MzEWdxn1BXLoglHyHd2SlPBxZxnJxChLnKYt0QkswPPtK69hAw4wTMABHSbgDWUC7hgUxeGiuy%2FieQ6Hvv1XDydvZo%2BNu52%2BOyG1OT2p7YhCz0Ntzv%2F2T%2FuYf875l7M%2F3R8dq%2BmNoemNQYczukM5Y%2Fi7BRBeTy8LxvQyz0B9BhnkEm5wKQ8c5MLFb7JCfH9bIcPHDZbXtNLa%2FkaLG6yuwOGiDTXouxyMuh5Ypqn%2BKbi7Y%2BIeGLB%2FpGiJKOUo2uA9XCMxvg0eyAoLrigiilA2AlU4fjPFeAFUYaZnP4vL4do%2FsZ1lGKEoMgIF3rIIPdcDJyLdMGiH6r6Jpet7HeHBYGBW2vx9%2FN%2FqG4c701GJ14zE36MtF2TS9%2FmgoCwQ%2FToJbsAkmF19K2TMEBMkUuCMiFgdPeLCDB9%2B29AatLwnML2nzn4PvccZjIncUzNRDFG47GQiPwrRYnkaJIOwyeldPOR11QyG4yFreum04%2FeNO0bNTCyzoqyCDQBTimC8q2ilUByUEigCkjI%2FwkfcuNfFH0NBYave2klB4TkpyB7Fb3612haVdFO%2FN4ZFIm9O7Yl9MwDbGdMTnR6Lx4VRYF%2FgnVGBt8zc6w2RFDjvTrLOvaszDZos43awzJl3dcws4TVfNXRRiyzUZhiQe2NlHkMms9gt5rNVy4YKagE3PhsskBKKLgvx2YQlfEmQOS7O2WlXky5tNfV5AoVZwG1pzO7QmHfWdcE08gtnF7tvXmf7Y7KLbeZ1LXa5%2F5CLAjAUQ71V4dP9PxhtcyK2T0TR5x5BVvI46OrqSgraektTnBfHrPu0XBSCpmV7XVzUtaMxHcqyHe8lRTx12%2FD7i3bfDGPc5dU2M4wHlURwmhdsv7f%2BgkOOs1Uh26BYQSKYVSsEykQSwJ%2B7j3GhL8ECqnVD5h5qvAJupOhgsCUla%2F6jUpSzV0zDVp0i6NiRt%2FwOlwkGc5mOAy2xhLNkTEL591s5F6orTwhGYuUmS4Vygeq%2BAt53f88%2FVVqqdCAZrsgFNWUr9Q11414xKU8spbLwXn9RsREqwyniZAduqhkVCSlTrde6b8xzQ1UhlxNe8dfWwYeMLWAkDfziIohpi2b9rsTS7arIDGYz4bg020gr95x7hmMcvevHoxZyHDPOuKk9dEmodg8BQgrFtGDWZMmf48XTx8xWK2b2vLGzHMeMmfWZFg2loMZtgnS6wrj1UgzTqlKGNqi6lvAvebinsB8basd5aVC7L6P4MVQJypn25BB31FDN9ccAfRScxz10NzWs%2Fa8SFSIOziCmz5SezrC%2F3zoK1Fm66NpVG44bzGi1QmsiDk2t8xQxM8YbHip32oTKG%2F20tWsa1oV7tNs3%2BnLDUZnTjL5ekyoJ%2BYwz8U8SYQk%2BXAs71GdgwXWhspl3MIMrtJaH%2F8xeD4TnIfX5dvBJboZ19JsjcZZQpkNVn8b5Qjkv8Obuy%2FXsa4NvzOjvnCUlu11S6opGukpKtW%2BdXp3mMVmZIItYbk1ivNypaxVDx0gRkE5Kf%2BzJKSdEhIB8gt%2BFWs7OUPzzGtAGYOxAr9LtAbL3OMNFcvyIi9xF4Muh2kW4tEzebW0R915PB9sK8Jwx1oSDgikAfjObd%2F1acCSfl3cfEcUcAqHUUyf5VYzxwk%2BJemaa9GHB4EH1bImpOAIGFlDAUmf5cFNvt3W42KX5lO%2B1%2F%2BTkOT1Dr1%2FwKn67%2F9enbDv476xz9x8%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

Here is the organization of the start screen to home screen when user launches the project. Important files that modify items in these screens : 

## Assets/Users/Settings/settings_list.csv

Contains a list of the settings that will be implemented in the project and can be disabled or enabled based on the questions answered by the user. The scrollview object holding these optional features must have the button gameobjects that lead to these features as the same name in this file. Look at the diagram for more clear organization.

## Assets/BadgeSystem/badges.csv

Contains a list of the available badges that the user can obtain. Currently, the headers are id, name, description, and rarity.

**id** - should be unique to each badge entry.

**name** - the name of the badge as seen by the user.

**description** - the description of the badge, may include how it can be obtained.

**rarity** - the value of the badge obtained, as some are easier than others to get. This also determines the badge asset used for showing the user their badge collection.

To obtain a badge, call the _BadgeSystem.ObtainBadge(int badgeID)_ somewhere appropriate in the scene (There should be a BadgeManager on the scene, as obtain badge is not a static method). 


![Canvas_Diagram](https://github.com/user-attachments/assets/180306d5-e751-4231-b80e-aac00285acb6)


