
*This page clarifies the interactions of user roles and is the only source of truth.*


## Pupil

### Tutee
- onRegister: `isPupil = true` (if specified on registration, requires subjects)

### Participant
- onRegister: `isParticipant = true` by default
- toTutee: if subjects are given

## Student

### Tutor
- onWixImport: `isStudent = true`
- onRegister: `isStudent = true` (if specified on registration, requires subjects)

- toInstructor: instructor screening
- need (tutor) screening to be matched: relation exists and `Screening.success = true`


### Instructor
- onWixImport / existing users: `isInstructor = false`
- onRegister: `isInstructor = true` (if specified)
    
- toTutor: if subjects are given + tutor screening 
- need (instructor) screening to allow course actions: relation exists and `InstructorScreening.success = true`

