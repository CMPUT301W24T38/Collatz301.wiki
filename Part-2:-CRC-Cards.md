Classes Brainstorming
* organizers ---
* attendees
* administrator
* event ---
* QRScanner
* QRGenerator ---
* EventManager
* AdminProfileManager
* AdminContentManager
* AttendeesManager
* NotificationManager
* AdminManager
* ImageManager
* OrganizersManager
* FirebaseManager(s)
* LocationTracker


Notes:
* various UI classes will be necessary as well but may be easier to plan once we have a more comprehensive list of classes and functionalities
* Firebase activities can be implemented as their own class(es) or as a part of other classes or a combination of both

## Organizer:

### Event
| Responsibilities | Collaborators |
| --- | --- |
| Keeps event title |  |
| Keeps organizer |  |
| Keeps event date |  |
| Keeps event description |  |
| Keeps event poster |  |

### Organizer
| Responsibilities | Collaborators |
| --- | --- |
| Keeps organizer name |  |

### OrganizerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display a list of attendees who have checked in |  |
| Display who is signed up to attend my event |  |
| Display event poster |  |
| Display where users are checking in from | Geolocation |
| Display how many times an attendee has checked into an event |  |

### OrganizerEventEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Create a new event |  |
| Limit the number of attendees that can sign up for an event |  |

### OrganizerQREditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Generate a unique QR code |  |
| Give option to reuse QR code |  |

### OrganizerNotificationManager
| Responsibilities | Collaborators |
| --- | --- |
| Send notifications to all attendees through the app |  |
| Receive alerts for important milestones |  |

### OrganizerStorageController
| Responsibilities | Collaborators |
| --- | --- |
| Store event details |  |
| Get most current attendee list |  |
| Link event, unique promotion QR code, event description, and event poster |  |

### EventDB
| Responsibilities | Collaborators |
| --- | --- |
| Create new events with unique promotion QR code, event description, and event poster |  |
| Update attendee list |  |
| Update events |  |

### EventDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | EventDB |

## Attendee:

### User
| Responsibilities | Collaborators |
| --- | --- |
| Keep name |  |
| Keep homepage |  |
| Keep contact information |  |
| Keep profile picture |  |

### AttendeeActivity
| Responsibilities | Collaborators |
| --- | --- |
| View event details and announcements |  |
| Browse event posters/event details of other events |  |
| Display registered event current and present |  |

### ProfileEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Upload a profile picture |  |
| Remove profile pictures |  |
| Update information such as name, homepage, and contact information |  |

### ProfilePictureGenerator
| Responsibilities | Collaborators |
| --- | --- |
| Generate and set default profile picture based on profile name | User |

### AttendeeNotificationManager
| Responsibilities | Collaborators |
| --- | --- |
| Receive push notifications with important updates from the event organizers |  |

### AttendeeStorageContoller
| Responsibilities | Collaborators |
| --- | --- |
| Store profile details |  |
| Get events signed up for |  |

### AttendeeDB
| Responsibilities | Collaborators |
| --- | --- |
| Create profile |  |
| Update information such as name, homepage, and contact information on  profile |  |
| Remove profile pictures |  |

### AttendeeDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | AttendeeDB |

## Administrator:

### AdministratorActivity
| Responsibilities | Collaborators |
| --- | --- |
| Browse events| AdministratorDB |
| Browse profiles | AdministratorDB |
| Browse images | AdministratorDB |

### AdministratorEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Remove events| AdministratorDB |
| Remove profiles | AdministratorDB |
| Remove images | AdministratorDB |

### AdministratorDB
| Responsibilities | Collaborators |
| --- | --- |
| Get all events | EventDB |
| Get all profiles | AttendeeDB |
| Get all images | ImageDB |

### AdministratorDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | AdministratorDB |

## Geolocation:

### GeolocationEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Enable or disable geolocation tracking for event verification|  |

### GeolocationDB
| Responsibilities | Collaborators |
| --- | --- |
| Get geolocation tracking for events | EventDB |

### GeolocationDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | GeolocationDB |

Images:
### ImageDB
| Responsibilities | Collaborators |
| --- | --- |
| Create lists for event posters and profile pictures |  |
| Updates event poster list | EventDB |
| Updates profile picture list | AttendeeDB |

### ImageDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | ImageDB |
