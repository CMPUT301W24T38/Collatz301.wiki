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
| Keeps limit on event signups |  |

### Organizer
| Responsibilities | Collaborators |
| --- | --- |
| Keeps organizer name |  |

### OrganizerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display a list of attendees who have checked in | OrganizerStorageController |
| Display who is signed up to attend my event | AttendeeDB |
| Display event poster | Event |
| Display where users are checking in from | Geolocation |
| Display how many times an attendee has checked into an event |  |

### OrganizerEventEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Create a new event | OrganizerStorageController |
| Limit the number of attendees that can sign up for an event | OrganizerStorageController |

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
| Store event details | Event |
| Get most current attendee list | EventDB |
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

### AttendeeStatus
| Responsibilities | Collaborators |
| --- | --- |
| Manage and track current check-in status |  |
| Manage and track event signups |  |

### AttendeeActivity
| Responsibilities | Collaborators |
| --- | --- |
| Check in to an event by scanning QR code | QRScanner |
| View event details and announcements |  |
| Browse event posters/event details of other events |  |
| Display registered event current and present |  |
| Sign up to attend an event from the event details |  |
| See what events I have signed up for | AttendeeStorageController |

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

### AttendeeStorageController
| Responsibilities | Collaborators |
| --- | --- |
| Store profile details |  |
| Get events signed up for | AttendeeStatus |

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

Check-in:
### QRScanner
| Responsibilities | Collaborators |
| --- | --- |
| Checks attendee in to event (increments check in count) | AttendeeStatus |
| Sends new check in to EventDB | EventDB |
