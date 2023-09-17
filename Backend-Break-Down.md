Planes of Tlessa is developed in PHP with the [Laravel](https://laravel.com/) framework.

The back end is broken up into three major sections: **Flare**, **Game** and **Admin** with a minor "module" known as `app\Http\` which holds authentication and minor bits that don't fit else where.

This document will give a high level over view of each, with appropriate links to other pages that break down the sections into their respective modules.

You will noticed through out this document, that as of September 2023, I have been thinking about Major refactoring in order to cleanup and move code around such that the application is more modular and confined.

Feel free to open PR's for any of the things below. As these things are cleaned up the document will also be cleaned up to reflect these changes.

### Flare

Flare holds the core logic of the game, such that it can be used across multiple modules inside of Game.

Flare contains three modules that are used by commands:

- Affix Generator
- MapGenerator
- Game Importer

Other aspects of Flare include:

- Server Fight
	+ Consists of services to handle:
		* Raid Fights (Bosses and Critters)
		* Regular Monster Fights
		* PVP Battles
		* Celestial Fights
- Models
	+ All the database models live here
		* Note: Ideally these would live with in each module in the `app\Game\` folder.		
- Builders
	+ Contains logic about building character details such as attack, attributes, defence and so on based on equipment, quest items, skills and other aspects of the game.
		* We have to be careful adding logic here, such that the job `CreateCharacterAttackData` in `app\Flare\Jobs` does not take longer then 1-2 seconds, in most cases it runs in milliseconds, but as characters start equipping better and stronger gear and has other items such as quest items or alchemy, this can start to slow down.

Flare also consists of code used in various Game modules.

> ### ATTN
>
> This aspect of the code base, aside from  from the four modules mentioned is currently being cleaned up. 
>
> There is too much happening here and new code should only be added here if it is generating something or being used in a module in Game that abstracts a large aspect of logic, i.e.: ServerFight 

Flare was always designed to be the games core logic folder where the logic placed here can either generate aspects of the game or abstract logic that can be used in multiple areas or does not fit in it's own module with in game (again, I.E.: ServerFight)

### Game

Game consists of multiple modules that make up the different features of the actual game it's self.

Each module is generally self isolated, although some modules may communicate between them selves making them co-dependant.

> #### ATTN 
>
> I, as the developer, do not like this aspect of the current code base and am striving to make each module inside of Game much more isolated from each other, such that any time one needs to talk to another - there is some kind of "bridge"

### Admin

Admin section consists of all the aspects of the admin section broken up into controllers with logic for exporting and importing game related data.

Admin is not separated into modules, instead each control effects each aspect of the Admin section.

> ### ATTN!
>
> If you are exploring the admin section, one thing you will run into, is that none of the forms have any kind of validation aside from back end request validation.
>
> The forms should make use of `old()` in laravel when the form is redirected back because of server side validation.

Admin also handles the export and import of various pieces of data.

## Other Aspects

The other aspects such as `app/Http/` contains controllers for:

- Registration/Login/Password Reset
- Marketing Features: i.e., `site.com/features` page.
- Information (Help I'm stuck section)
- Releases Page
- Requesting to be unbanned.

## Final Thoughts

Currently, as of September 2023, I am working on tests for all of these areas, I am starting with the service tests and then working up towards the controller tests.

You can see the tests being written in the `tests/` directory under `unit/`. I do have other tests written, however, I am currently re-writing a lot of the tests to make sure the game in all it's important areas is thoroughly tested.

