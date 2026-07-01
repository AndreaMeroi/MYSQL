## Group by


# Contare quanti iscritti ci sono stati ogni anno

SELECT COUNT(id) AS `number_of_students`, YEAR(enrolment_date) `enrolment_date`
FROM students
GROUP BY enrolment_date

# Contare gli insegnanti che hanno l'ufficio nello stesso edificio
 
SELECT COUNT(id) AS `tot_teachers`, teachers.office_address
FROM teachers
GROUP BY teachers.office_address


# Calcolare la media dei voti di ogni appello d'esame

SELECT exam_id, AVG(vote)
FROM exam_student
GROUP BY exam_id


# Contare quanti corsi di laurea ci sono per ogni dipartimento

SELECT COUNT(`id`), department_id
FROM degrees
GROUP BY department_id


## Joins:

# Selezionare tutti gli studenti iscritti al Corso di Laurea in Economia

SELECT students.name, students.surname, degrees.name
FROM degrees
JOIN students ON degrees.id = students.degree_id
WHERE degrees.NAME = "Corso di Laurea in Economia"


# Selezionare tutti i Corsi di Laurea Magistrale del Dipartimento di Neuroscienze

SELECT departments.name, degrees.name
FROM departments
JOIN degrees ON departments.id = degrees.department_id
WHERE departments.name = "Dipartimento di Neuroscienze"


# Selezionare tutti i corsi in cui insegna Fulvio Amato (id=44)

SELECT teachers.id, teachers.name, teachers.surname, courses.id, courses.name
FROM teachers
JOIN course_teacher ON teachers.id = course_teacher.teacher_id
JOIN courses ON courses.id = course_teacher.course_id
WHERE teachers.id = 44


# Selezionare tutti gli studenti con i dati relativi al corso di laurea a cui sono iscritti e il relativo dipartimento, in ordine alfabetico per cognome e nome

SELECT students.name, students.surname, degrees.name, degrees.level, degrees.address, degrees.email, degrees.website , departments.name AS `department_name`
FROM departments
JOIN degrees ON departments.id = degrees.department_id
JOIN students ON degrees.id = students.degree_id
ORDER BY students.surname ASC

# Selezionare tutti i corsi di laurea con i relativi corsi e insegnanti

SELECT degrees.name AS `corso_di_laurea`, courses.name AS `nome_corso `, teachers.name AS `teacher_name`, teachers.surname AS `teacher_surname`
FROM degrees
JOIN courses ON degrees.id = courses.degree_id
JOIN course_teacher ON courses.id = course_teacher.course_id
JOIN teachers ON teachers.id = course_teacher.teacher_id

# Selezionare tutti i docenti che insegnano nel Dipartimento di Matematica (54)

SELECT DISTINCT teachers.name, teachers.surname
FROM departments
JOIN degrees ON departments.id = degrees.department_id
JOIN courses ON degrees.id = courses.degree_id
JOIN course_teacher ON courses.id = course_teacher.course_id
JOIN teachers ON teachers.id = course_teacher.teacher_id
WHERE departments.name = "Dipartimento di Matematica"


# BONUS: Selezionare per ogni studente il numero di tentativi sostenuti per ogni esame, stampando anche il voto massimo. Successivamente, filtrare i tentativi con voto minimo 18.
 
SELECT COUNT(exams.id), students.name, students.surname, MAX(exam_student.vote) AS `voto_massimo`
FROM exams
JOIN exam_student ON exams.id = exam_student.exam_id
JOIN students ON students.id = exam_student.student_id
WHERE exam_student.vote >= 18
GROUP BY students.id
