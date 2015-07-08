# Team NSAID
## Project: Goto Paws

Team NSAID is Nelma Perera, Sam Morris, Alex Adams, Ian Smith, and Daniela Reyes. Why GotoPaws? It's a lame basic joke.

# Introduction

## Problem

People who are looking to adopt a shelter pet may not know their options when it comes to looking for a shelter to find a pet in, what pets are available in their area, and what pet-centric resources are available in their city.

GotoPaws exists to provide one place for people to find information about shelters in their area, parks, vets, and groomers, as well as pets up for adoption.

Addionally, many people who want to find a specific breed of animal are willing to travel to different cities in order to find their future furball. These people may be doubly unfamiliar with the resources available to them in another city, but with Goto Paws they can find them easily.

## Use Cases

Case #1: Holly lives in La Vernia, about an hour away from San Antonio, and she wants to adopt a dog. She really has her heart set on a bull terrier, and has been dropping the one local shelter but she can never seem to find one. She'd be willing to travel to a neighboring city but she doesn't know what shelters exist there, and doesn't want to go to the trouble of driving all over a strange town and possibly not find a new bull terrier pal. Using GotoPaws, she's able to get a list of many cities' worth of pets, sortable by breed, and she finds a bull terrier Cookie in foster care in Dallas. She finds Cookie's shelter, calls them and sets up a weekend appointment to drive up and meet him.

Case #2: Winston uses GotoPaws to find a cat in a local shelter. He adopts a Siamese cat, Hamburger, who had been stuck in a shelter because he had some ringworm which scared some potential adopters away. Winston thinks he rocks though and he has been taking care of Hamburger. He's treating him with antifungal provided by the shelter, but he runs out before it clears up. Using GotoPaws Winston finds a veterinarian in his city and books an appointment from their site. After another week of treatment Hamburger is looking good! Winston finds a local groomer to take Hammy to as a celebration.

Case #3: Oscar is a new transplant to Houston after receiving a job offer there. He is renting a new house with a big yard, and is enjoying his new but unfamiliar city. He's also very active and is looking for a dog to be his jogging partner. While he's not particular about breed or age, his lease on his house has a weight limit on pets and he really wants a dog that's no couch potato. Using GotoPaws, he's able to find a medium weight dog, Charlie, at a local shelter as well as a nearby dog park. He's not sure that Charlie's the dog for him, but when he goes to meet Charlie and her foster at the dog park Charlie runs around it like a mad woman. Oscar is super excited to know that she's as high energy as him and they go back to the shelter to sign adoption papers.

## Design

### RESTful API

We used Apiary to create an API mock and document. Our api documentation is available at (http://docs.gotopaws1.apiary.io/). The API mock server is available at (http://private-300ca-nsaid.apiary-mock.com/) serving mock json responses.

Apiary features GitHub integration, instant API mock, generated documentation, integrated code samples, debugging and automated testing.

Our api features calls that allow outside services to access the data in the json format. Data models used in the gotopaws project include Pets, Shelters, and Cities. All are accessible through the api.

http://private-300ca-nsaid.apiary-mock.com/pets/

Returns a json object including a list of pet dictionaries, including the petsid, name, age, size, breed, shelter, city, and pic_url key/value pairs.

http://private-300ca-nsaid.apiary-mock.com/shelters/

Returns a json object including a list of shelter dictionaries, including the id, name, address1, city, state, phone, email, and pets key/value pairs.

http://private-300ca-nsaid.apiary-mock.com/cities/

Returns a json object including a list of city dictionaries, including the name, state, country, shelters, pets, and vet_url key/value pairs.

### DB Models

Our database models can be viewed in UML form at the (https://github.com/nsaid-team/gotopaws/blob/dev-branch/UML.pdf) location.

The data models used for this project are Pets, Shelters, and Models.

Pets represents a table containing:

- petsid, a primary key
- name, a max length 100 CharField django.db.models.Model object
- age,a max length 20 CharField django.db.models.Model object
- size, a max length 20 CharField django.db.models.Model object
- breed, a max length 100 CharField django.db.models.Model object
- shelter, a max length 100 CharField django.db.models.Model object
- city, a foreign key for the Cities table
- pic_url, a max length 500 CharField django.db.models.Model object

Shelters represents a table containing:

- shelterid, a primary key
- name, a max length 300 CharField django.db.models.Model object
- address, a max length 200 CharField django.db.models.Model object
- city, a foreign key for the Cities table
- state, a max length 50 CharField django.db.models.Model object
- phone, a max length 50 CharField django.db.models.Model object
- email = a max length 100 CharField django.db.models.Model object
- hours = a max length 200 CharField django.db.models.Model object

Cities represents a table containing:

- name, part of a composite primary key, a max length 100 CharField django.db.models.Model object
- state, part of a composite primary key, a max length 300 CharField django.db.models.Model object
- country, a max length 100 CharField django.db.models.Model object
- vet_url, a max length 500 CharField django.db.models.Model object

###HTML
We mixed and matched templates using Bootstrap-3.3.5-dist (www.getBootstrap.com). The nav-bar is copied statically across each file we make. Currently, all of our links are static references to other html pages. The pictures all live in an img folder and are referenced statically by relative locations. If the html files or the img files move, the website will break. We will later implemtent dynamic loading of all assets.

###JavaScript
We are using AngularJS to serve dynamic content to our front end. It is currently not doing anything. We are using the {% verbatim %} {% endverbatim %} tags to prevent django from running our AngularJS expressions as its own. jQuery is also included with Bootstrap, but we aren't using it.

# Tests

unit tests of the models

# Platform

We used the rackspace open cloud platform (http://www.rackspace.com/cloud) to host our website on a URL provided by namecheap (https://www.namecheap.com). For server installation and setup we used a presentation by Everett, a rackspace employee (http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/). Our rackspace VM utilizes Django to create the framework for our website and to link URLs to html pages (https://www.djangoproject.com).