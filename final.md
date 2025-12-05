# API for Standards
```
Type: GET 
```

# ✅ **Request**

### **Headers**

```http
Authorization: Bearer <JWT>
Accept: application/json
```

### **Request Body**

None.

---


# ✅ **Response (200 OK)**


```json
{
  "frameworkId": "CCSS",
  "frameworkName": "Common Core State Standards",
 
  "subjectId": "MATH",
  "subjectName": "Mathematics",
 
  "grades": ["K", "1", "2", "3", "4", "5", "6", "7", "8"],
 
  "standardsHierarchy": [
    {
      "grade": "5",
      "domains": [
        {
          "id": "NF",
          "name": "Number & Operations—Fractions",
          "level": 1,
 
          "standards": [
            {
              "id": "CCSS.MATH.CONTENT.5.NF.A.1",
              "name": "Add and subtract fractions with unlike denominators",
              "level": 2,
              "children": []
            },
            {
              "id": "CCSS.MATH.CONTENT.5.NF.A.2",
              "name": "Solve word problems involving addition and subtraction of fractions",
              "level": 2,
              "children": []
            }
          ]
        },
        {
          "id": "OA",
          "name": "Operations & Algebraic Thinking",
          "level": 1,
          "children": [
            {
              "id": "CCSS.MATH.CONTENT.5.OA.A.1",
              "name": "Use parentheses, brackets, or braces in numerical expressions",
              "level": 2,
              "children": [
                {
                  "id": "CCSS.MATH.CONTENT.5.OA.A.1.a",
                  "name": "Interpret the meaning of grouping symbols",
                  "level": 3,
                  "children": []
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

# API for Tagged Content
```
Type: GET 
```

# ✅ **Request**

### **Headers**

```http
Authorization: Bearer <JWT>
Accept: application/json
```

### **Request Body**

None.

---


# ✅ **Response (200 OK)**
```json
{
  "itemId": "2FA24398-8DAD-4FA4-9A76-0F674B16F4C5",
  "itemName": "1:1 Device Care",
  "itemType": "Lesson",
  "availableLanguages": ["EN"],
  "lowGrade": 6,
  "highGrade": 6,
  "completionTimeMinutes": 15,
  "scoreType": "XofY",
  "topic": "AI literacy" ,
  "product": "EasyTech",
  "skill": "Online Safety & Digital Citizenship",
  "skillGroup": "Online Safety & Digital Citizenship",
  "learningComponent": "Video",

  "itemDescription": "This lesson teaches students how to properly care for their school-issued devices...",

  "cipaFlag": false, 
  "alignedStandards": [
    {
      "standardId": "CCSS.ELA-LITERACY.W.6.6",
      "standardName": "Use technology to produce and publish writing...",
      "framework": "CCSS",
      "subject": "ELA",
      "grade": "6"
    },
    {
      "standardId": "ISTE.3B",
      "standardName": "Students communicate clearly and express themselves...",
      "framework": "ISTE",
      "subject": "Digital Citizenship",
      "grade": "6"
    }
  ],

  "playerId": "2FD1ADD5-F5F6-45A8-B4BA-25969DA50238",
  "playerName": "New Raster Lesson",

  "createdDate": "2025-04-25",
  "updatedDate": "2025-05-18T10:30:00Z",

  "inBlendedSequence": true,
  "timeTracking": "Not Supported",
  "isHidden": false,
  "launchCount": 14,

  "itemLink": "https://teacher.learning.com/api/redirect/2fa24398-8dad-4fa4-9a76-0f674b16f4c5",
  "ltiLink": "https://docker.learning.com/contentdeliveryservice/api/launch/byitemid/2fa24398-8dad-4fa4-9a76-0f674b16f4c5/en",
  "catalogUrl": "https://catalog.learning.com/lesson/gvq6l/1-1-device-care"
}
```


# API  for Topics
```
Type: GET 
```

# ✅ **Request**

### **Headers**

```http
Authorization: Bearer <JWT>
Accept: application/json
```

### **Request Body**

None.

---


# ✅ **Response (200 OK)**

```json
{
  "topics": [
    {
      "id": "topic-001",
      "name": "Digital Citizenship",
      "description": "Understanding responsible technology use.",
    },
    {
      "id": "topic-002",
      "name": "Online Safety",
      "description": "Covers privacy, secure passwords, and online risks.",
    }
  ]
}
```



# API for User Products

```
Type: GET 
```
---

# ✅ **Request**

### **Headers**

```http
Authorization: Bearer <JWT>
Accept: application/json
```

### **Body**

None.

---

# ✅ **Response (200 OK)**

```json
{
  "products": [
    {
      "id": "prod-digital-citizenship",
      "name": "Digital Citizenship Curriculum",
      "description": "Covers online safety, privacy, and responsible technology use.",
    },
    {
      "id": "prod-tech-foundations",
      "name": "Tech Foundations",
      "description": "Basic computer skills, typing, and fundamental digital literacy.",
    }
  ]
}
```



# API for User Pathways 
```
Type: GET 
```

## **Purpose**

Retrieve all *User Pathways* available to every user in the system.

### **Headers**

```http
Authorization: Bearer <JWT>
Accept: application/json
```

### **Body**

None.

---

# ✅ **Response (200 OK)**

```json
{
  "pathways": [
    {
      "sequenceId": "global-pathway-001",
      "name": "Digital Citizenship Starter Pathway",         
      "sequence": [
        {
          "unitId": "unit-01",
          "unitName": "Online Safety Basics",
          "lessons": [
            {
              "lessonId": "lesson-1001"
            },
            {
              "lessonId": "lesson-1002",
            }
          ]
        },
        {
          "unitId": "unit-02",
          "unitName": "Digital Footprint Awareness",
          "lessons": [
            {
              "lessonId": "lesson-2001"
            }
          ]
        }
      ]
    }
  ]
}
```


# API for Global Pathways
```
Type: GET 
```

### **Headers**

```http
Authorization: Bearer <JWT>
Accept: application/json
```

### **Body**

None.

---

# ✅ **Response (200 OK)**

```json
{
  "pathways": [
    {
      "sequenceId": "global-pathway-001",
      "name": "Digital Citizenship Starter Pathway",         
      "sequence": [
        {
          "unitId": "unit-01",
          "unitName": "Online Safety Basics",
          "lessons": [
            {
              "lessonId": "lesson-1001"
            },
            {
              "lessonId": "lesson-1002",
            }
          ]
        },
        {
          "unitId": "unit-02",
          "unitName": "Digital Footprint Awareness",
          "lessons": [
            {
              "lessonId": "lesson-2001"
            }
          ]
        }
      ]
    }
  ]
}
```