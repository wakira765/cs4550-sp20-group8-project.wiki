Conditions Object {
    id: int,
    name: string,
    user: User
}

DrugComment Object {
    id: int,
    text: String,
    date: String,
    productNdc: String,
    author: String,
    isDoctor: Boolean
}

Searches Object {
    id: int,
    user: User,
    searchText: String,
    valueType: String
}

Subscription Object {
    id: int,
    productNdc: String,
    user: User
}

User Object {
    id: int,
    firstName: String,
    lastName: String,
    userName: String,
    password: String,
    dob: String,
    email: string,
    height: int,
    gender: String,
    isDoctor: Boolean,
    medicalID: String
}