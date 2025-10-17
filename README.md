# insem1
building a react that forms that validates email and passwordbefore submission



import React, { useState } from "react";
import "./App.css"; // for optional styling

function App() {
  const [email, setEmail] = useState("");
  const [purpose, setPurpose] = useState("");
  const [errors, setErrors] = useState({});
  const [submitted, setSubmitted] = useState(false);

  const validate = () => {
    const newErrors = {};
    const emailRegex = /^[^@\s]+@[^@\s]+\.[^@\s]+$/;

    if (!email) newErrors.email = "Email is required";
    else if (!emailRegex.test(email)) newErrors.email = "Enter a valid email";

    if (!purpose) newErrors.purpose = "Please select a purpose";

    return newErrors;
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const validationErrors = validate();
    setErrors(validationErrors);

    if (Object.keys(validationErrors).length === 0) {
      setSubmitted(true);
      setTimeout(() => {
        setEmail("");
        setPurpose("");
        setSubmitted(false);
      }, 2000);
    }
  };

  return (
    <div className="container">
      <form className="form" onSubmit={handleSubmit}>
        <h2 className="title">Submission Form</h2>

        <label>Email:</label>
        <input
          type="email"
          value={email}
          placeholder="you@example.com"
          onChange={(e) => setEmail(e.target.value)}
          className={errors.email ? "invalid" : ""}
        />
        {errors.email && <p className="error">{errors.email}</p>}

        <label>Purpose of Submission:</label>
        <select
          value={purpose}
          onChange={(e) => setPurpose(e.target.value)}
          className={errors.purpose ? "invalid" : ""}
        >
          <option value="">-- Select --</option>
          <option value="feedback">Feedback</option>
          <option value="support">Support</option>
          <option value="bug">Bug Report</option>
          <option value="other">Other</option>
        </select>
        {errors.purpose && <p className="error">{errors.purpose}</p>}

        <button type="submit" disabled={submitted}>
          {submitted ? "Submitted ✓" : "Submit"}
        </button>

        {submitted && <p className="success">Form submitted successfully!</p>}
      </form>
    </div>
  );
}

export default App;
