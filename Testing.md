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
    let userObj = {
      name: "TestUser",
      email: "test@test.com",
      role: "admin",
      password: "12345678",
    };
    user = new User(userObj);
    user = await user.save();
    token = await user.generateToken();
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
