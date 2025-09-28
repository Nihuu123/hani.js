
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener("click", function(e) {
    e.preventDefault();
    document.querySelector(this.getAttribute("href")).scrollIntoView({
      behavior: "smooth"
    });
  });
});

document.getElementById("contactForm").addEventListener("submit", function(e) {
  e.preventDefault();

  let name = document.getElementById("Niharika").value;
  let email = document.getElementById("niharika7173@gmail.com").value;
  let message = document.getElementById("Hello").value;

  if (name && email && message) {
    document.getElementById("formMessage").innerText = "✅ Thank you, " + name + "! Your message has been sent.";
    this.reset();
  } else {
    document.getElementById("formMessage").innerText = "⚠️ Please fill all fields.";
  }
});
