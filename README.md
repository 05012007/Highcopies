rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // REMPLACEZ par l'email de votre compte administrateur
    function isAdmin() {
      return request.auth != null && request.auth.token.email == 'VOTRE_EMAIL_ADMIN@gmail.com';
    }

    function validOrder() {
      let d = request.resource.data;
      return d.keys().hasOnly(['name','phone','address','productId','productName','size','qty','unitPrice','status','createdAt'])
        && d.name is string && d.name.size() >= 2 && d.name.size() <= 80
        && d.phone is string && d.phone.size() >= 8 && d.phone.size() <= 20
        && d.address is string && d.address.size() >= 5 && d.address.size() <= 250
        && d.productId is string && d.productId.size() <= 40
        && d.productName is string && d.productName.size() <= 80
        && d.size is string && d.size.size() <= 10
        && d.qty is int && d.qty >= 1 && d.qty <= 20
        && d.unitPrice is number
        && d.unitPrice == get(/databases/$(database)/documents/products/$(d.productId)).data.price
        && d.status == 'nouvelle'
        && d.createdAt == request.time;
    }

    match /products/{id} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /orders/{id} {
      allow create: if validOrder();
      allow read, update, delete: if isAdmin();
    }
  }
}
