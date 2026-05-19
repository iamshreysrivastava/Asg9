 CRUD Operations on Student Entity in Express using Pug


Express Student Crud With Pug
CRUD Operations on Student Entity in Express using Pug
1. Create Project
mkdir student-crud
cd student-crud
npm init -y
npm install express pug body-parser method-override
________________________________________
2. Project Structure
student-crud/
│
├── app.js
├── package.json
├── routes/
│   └── studentRoutes.js
├── controllers/
│   └── studentController.js
├── views/
│   ├── index.pug
│   ├── addStudent.pug
│   ├── editStudent.pug
│   └── layout.pug
└── public/
________________________________________
3. app.js
const express = require('express');
const bodyParser = require('body-parser');
const methodOverride = require('method-override');

const studentRoutes = require('./routes/studentRoutes');

const app = express();

app.set('view engine', 'pug');
app.set('views', './views');

app.use(bodyParser.urlencoded({ extended: true }));
app.use(methodOverride('_method'));
app.use(express.static('public'));

app.use('/', studentRoutes);

app.listen(3000, () => {
    console.log('Server running on http://localhost:3000');
});
________________________________________
4. controllers/studentController.js
let students = [
    { id: 1, name: 'Ankit', course: 'MCA', marks: 88 },
    { id: 2, name: 'Riya', course: 'BCA', marks: 92 }
];

exports.getAllStudents = (req, res) => {
    res.render('index', { students });
};

exports.showAddForm = (req, res) => {
    res.render('addStudent');
};

exports.addStudent = (req, res) => {
    const { name, course, marks } = req.body;

    const newStudent = {
        id: students.length + 1,
        name,
        course,
        marks
    };

    students.push(newStudent);

    res.redirect('/');
};

exports.showEditForm = (req, res) => {
    const id = parseInt(req.params.id);

    const student = students.find(s => s.id === id);

    res.render('editStudent', { student });
};

________________________________________
5. routes/studentRoutes.js
const express = require('express');
const router = express.Router();

const studentController = require('../controllers/studentController');

router.get('/', studentController.getAllStudents);

router.get('/add', studentController.showAddForm);
router.post('/add', studentController.addStudent);

router.get('/edit/:id', studentController.showEditForm);
router.put('/edit/:id', studentController.updateStudent);

router.delete('/delete/:id', studentController.deleteStudent);

module.exports = router;
________________________________________
6. views/layout.pug
doctype html
html
  head
    title Student CRUD
    style.
      body {
        font-family: Arial;
        margin: 20px;
      }
      table {
        border-collapse: collapse;
        width: 80%;
      }
      th, td {
        border: 1px solid black;
        padding: 10px;
      }
      a {
        margin-right: 10px;
      }
  body
    block content
________________________________________
7. views/index.pug
extends layout

block content
  h1 Student List

  a(href='/add') Add Student

  br
  br

  table
    tr
      th ID
      th Name
      th Course
      th Marks
      th Actions

    each student in students
      tr
        td= student.id
        td= student.name
        td= student.course
        td= student.marks
        td
          a(href=`/edit/${student.id}`) Edit

          form(action=`/delete/${student.id}?_method=DELETE`, method='POST', style='display:inline')
            button(type='submit') Delete
________________________________________
8. views/addStudent.pug
extends layout

block content
  h1 Add Student

  form(action='/add', method='POST')
    div
      label Name:
      input(type='text', name='name', required)

    br

    div
      label Course:
      input(type='text', name='course', required)

    br

    div
      label Marks:
      input(type='number', name='marks', required)

    br

    button(type='submit') Add Student
________________________________________
9. views/editStudent.pug
extends layout

block content
  h1 Edit Student

  form(action=`/edit/${student.id}?_method=PUT`, method='POST')
    div
      label Name:
      input(type='text', name='name', value=student.name)

    br

    div
      label Course:
      input(type='text', name='course', value=student.course)

    br

    div
      label Marks:
      input(type='number', name='marks', value=student.marks)

    br

    button(type='submit') Update Student
________________________________________
10. Run Application
node app.js
Open browser:
http://localhost:3000
________________________________________
CRUD Operations Implemented
Operation	HTTP Method	Route
Create Student	POST	/add
Read Students	GET	/
Update Student	PUT	/edit/:id
Delete Student	DELETE	/delete/:id
 
