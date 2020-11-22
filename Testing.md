# Testing

## Boilerplate code

```javascript
const request = require("supertest");
const User = require("../database/models/user");

const setupDB = require("./utils/dbSetup");
const app = require("../app");


describe("Test tesing", () => {
  let user;
  let token;
  setupDB("testing");

  beforeEach(async () => {
    user = new User({
      name: "TestUser",
      email: "test@test.com",
      role: "admin",
      password: "12345678",
    })
    user = await user.save();
    const res = await request(app).post('/login').send({email: user.email, password: user.password});
    token = res.body.token;
  });

  test("Get endpoint", async done => {
    await request(app).get('/test/')
      .expect(200, "Tes")
    done();
  });

  test("Get login", async  done => {
    let res = await request(app).get('/login')
      .set("Authorization", `Bearer ${token}`)

    console.log(res.body);
    done();
  })

  test("Null", () => {
    expect(1).toBe(1);
  });
})
```
