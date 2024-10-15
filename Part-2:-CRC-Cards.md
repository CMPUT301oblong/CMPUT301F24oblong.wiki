# Entrant
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Join Waitlist  | Event  |
| Leave Waitlist  | Notification  |
| Store entered events  | QR Code Scanner  |
| Update information  |   |
| Add/update/remove profile pictures  |   |
| Receive notifications  |   |
| Accept invitations  |   |
| Decline invitations  |   |
| Scans QR codes  |   |

# Organizers
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Create events  | Event  |
| Saves created events  | Notification  |
| Upload event poster  | QR Code  |
| Create facility profile  | Entrant  |
| Send notifications to selected/unselected entrant  | Map  |
| View list of chosen entrants  |   |
| View entrant locations  |   |

# Admin
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Remove events  | Event  |
| Remove profiles  | Entrants  |
| Remove event images  | Organizers  |
| Remove hashed QR data  |   |
| Can browse events  |   |
| Can browse images  |   |
| Remove facilities  |   |

# Event
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Holds information about the event  | Entrant  |
| Holds QR code  | Admin  |
|   | Organizers  |
|   | QR code  |
|   | Lottery  |

# Lottery
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Draws Entrants  | Event  |

# QR code
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Links to an event  | QR code scanner  |
| Is scanned by a QR code reader  | Event  |
|   | Entrant  |
|   | Organizer  |

# QR code scanner
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Uses camera and scans for QR code  | Entrant  |
| Is scanned by a QR code reader  | QR code  |

# Map
| Responsibilities  | Collaborators |
| ------------- | ------------- |
| Holds information about all entrant coordinates  | Entrant  |
| Show user locations  |   |