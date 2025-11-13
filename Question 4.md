Question 4



4.1) *Members Database*



use members\_10297849



4.2) *Members Collection*



db.members.insertMany(\[

&nbsp; {

&nbsp;   MemberName: "Debbie",

&nbsp;   MemberSurname: "Theart",

&nbsp;   MemberDOB: ISODate("1980-03-17")

&nbsp; },

&nbsp; {

&nbsp;   MemberName: "Thomas",

&nbsp;   MemberSurname: "Duncan",

&nbsp;   MemberDOB: ISODate("1976-08-12")

&nbsp; }

])



4.3) *List of Notes in collection*



db.members.find()



4.4) *Members born after 1979-01-12*



db.members.find({

&nbsp; MemberDOB: { $gt: ISODate("1979-01-12") }

})

