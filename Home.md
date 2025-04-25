Music App Wiki:

Table of Contents:
1. Project Overview
2. Features
3. Technical Stack
4. API Integration
5. Pages & Components
6. Styling Guide

1. Project Overview:
A modern music discovery application built with Ionic and Angular that allows users to:
-Browse top artists globally
-Search for music content
-Find nearby music events
-View detailed artist information

2. Features:
Tab 1 - Top Artists:
-Displays global top 50 artists
-Interactive artist cards with hover effects
-Expandable artist information
-Top albums preview
-Links to artist's Last.fm profile

Tab 2 - Search:
-Multi-category search functionality
-Artist search
-Track search
-Album search
-Real-time search results
-Interactive cards with animations
-Search history tracking

Tab 3 - Events
-Location-based event discovery
-Search events by artist or location
-Interactive event cards
-Geolocation integration
-Toggle between search modes

3. Technical Stack:
-Framework: Ionic/Angular
-API: Last.fm API
-Styling: SCSS
-Location Services: Capacitor Geolocation
-State Management: Angular Services

4. API Integration:
Using Last.fm API
Base URL: https://ws.audioscrobbler.com/2.0/

Methods used:
-chart.gettopartists
-artist.getinfo
-artist.gettopalbums
-track.search
-album.search

5. Pages and Components:
Tab 1:
-Artist List
-Artist Bio
-Album Grid

Tab 2:
-Search Bars
-Results Grid
-History Section

Tab 3:
-Location Toggle
-Event Cards
-Search Container

6. Styling Guide:

Colour Variables used:
--ion-color-primary
--ion-color-secondary
--ion-color-tertiary
--ion-color-light
--ion-color-medium
--ion-color-dark

Animation Classes used:
- fadeIn
- slideDown
- pulse
- transform transitions







