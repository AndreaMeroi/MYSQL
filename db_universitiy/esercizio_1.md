1. Selezionare tutti gli studenti nati nel 1990 (160)

SELECT * 
FROM `students`
WHERE `date_of_birth` >= '1990-01-01' 
AND `date_of_birth` <= '1990-12-31'

2. Selezionare tutti i corsi che valgono più di 10 crediti (479)

SELECT * 
FROM `courses`
WHERE `cfu` > '10'


3. Selezionare tutti gli studenti che hanno più di 30 anni

SELECT *
FROM `students`
WHERE TIMESTAMPDIFF(YEAR, `date_of_birth`, CURDATE()) > 30


4. Selezionare tutti i corsi del primo semestre del primo anno di un qualsiasi corso di
laurea (286)

SELECT * 
FROM `courses`
WHERE `period` = 'I semestre'
AND `year` = '1'

5. Selezionare tutti gli appelli d'esame che avvengono nel pomeriggio (dopo le 14) del
20/06/2020 (21)

SELECT * 
FROM `exams`
WHERE `date` = '2020-06-20'
AND `hour` >= '14:00:00'



6. Selezionare tutti i corsi di laurea magistrale (38)

SELECT * 
FROM `degrees`
WHERE `level` = 'magistrale'


7. Da quanti dipartimenti è composta l'università? (12)

SELECT COUNT(`id`)
FROM `departments`

8. Quanti sono gli insegnanti che non hanno un numero di telefono? (50)

SELECT*
FROM `teachers`
WHERE `phone` IS NULL

# selezionare tutti i corsi che non hanno un sito web 

SELECT * 
FROM `courses` 
WHERE `website` IS NULL

# selezionare TUTTI GLI INSEGNANTI CHE HANNO IL NUMERO DI TELEFONO (50)

SELECT *
FROM teachers
WHERE phone IS NOT NULL

# selezioninamo tutti gli appelli di esame dei mesi di giugno e luglio 2020 (2634)

SELECT *
FROM `exams`
WHERE MONTH (`date`) = 6
OR MONTH (`date`) = 7 ; 

OPPURE

SELECT *
FROM `exams`
WHERE `date` BETWEEN '2020-06-01' 
AND '2020-07-31'

# selezioninamo IL NUMERO TOTALE DEGLI STUDENTI ISCRITTI (5000)

SELECT COUNT(id) 
FROM `students`

# selezioninamo IL NUMERO TOTALE DEGLI STUDENTI ISCRITTI (5000)

SELECT COUNT(id) AS `iscritti_totali`
FROM `students` 

# contare i corsi raggruppati per cfu (13)

SELECT COUNT(id) AS `corsi_per_cfu`, `cfu`
FROM courses
GROUP BY cfu

# Contare gli studenti per anno di nascita (32)

SELECT COUNT(`id`) AS `total_students`, YEAR (`date_of_birth`) AS `year_of_birth`
FROM `students`
GROUP BY `year_of_birth`


# selezionare il voto più basso dato ad ogni appello d'esame 

SELECT MIN(`vote`) AS `minimum_vote`, `exam_id`
FROM `exam_student`
GROUP BY `exam_id`

# contare gli appelli d'esame del mese di luglio raggruppati per giorno 

SELECT COUNT('id') AS `total_exams`, DAY(`date`) AS `day_in July`
FROM exams
WHERE MONTH(`date`) = 7
GROUP BY `day_in July`

# SELEZIONARE LE INFORMAZIONI SUL CORSO CON ID= 144, CON TUTTI I RELATIVI APPELLI D'ESAME 

SELECT courses.id, courses.name, courses.description, courses.period, courses.year, courses.cfu, courses.website, exams.hour,exams.date, exams.location, exams.address
FROM `courses`
JOIN  `exams` ON exams.course_id = courses.id 
WHERE courses.id = 144

# SELEZIONARE a quale dipartimento appartiene il corso di laurea in diritto dell'economia

SELECT departments.*
FROM degrees
JOIN departments ON degrees.department_id = departments.id
WHERE degrees.name = "corso di laurea in diritto dell'economia"

# selezionare tutti gli appelli d'esame del corso di laurea magistrale in fisica del primo anno 

SELECT *
FROM degrees
JOIN courses ON courses.degree_id = degrees.id
JOIN exams ON exams.course_id = courses.id
WHERE degrees.NAME = "corso di laurea magistrale in fisica"
AND courses.year = 1

# selezionare tutti i docenti che insegnano nel corso di laurea in lettere (21)

SELECT DISTINCT teachers.name, teachers.surname, teachers.phone, teachers.email
FROM teachers
JOIN course_teacher ON course_teacher.teacher_id = teachers.id
JOIN courses ON courses.id = course_teacher.course_id
JOIN degrees ON courses.degree_id = degrees.id
WHERE degrees.name = "corso di laurea in lettere"


# seleziona il libretto universitario di Mirco messina (matricola n. 620320)

/*
nome
cognome 
n registrazione
nomi corsi frequentati 
id corsi frequentati 
date esami 
voti esami 
*/

SELECT students.name, students.surname, students.registration_number, courses.name, courses.id, exams.date, exam_student.vote
FROM exam_student
JOIN students ON students.id = exam_student.student_id
JOIN exams ON exams.id = exam_student.exam_id
JOIN courses ON courses.id = exams.course_id
WHERE students.name = "mirco"
And students.surname = "messina"
AND exam_student.vote >= 18

