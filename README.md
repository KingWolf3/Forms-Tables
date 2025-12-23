# Assignment 3 - Forms & Tables

OnRamp assignment repository.



<!-- From my limited knowledge of swift, I thought you can call scripts/components from other files. 

The idea was to keep the html file clean and readable. It's a little more complicated than I thought (Lol) since htmkl dosn't have a component system like swift.

Below is the refinded code ChatGPT gave me which worked, But since my knowlegde of Js is very limited, I felt just adding the code to the file directly would be better>



<!-- About You field (loaded from external file)
  <div id="outside-form-container"></div>

  <script>
  fetch('OutsideFormTest.html')
    .then((response) => {
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.text();
    })
    .then((html) => {
      const container = document.getElementById('outside-form-container');
      container.innerHTML = html;

      // Wire up behavior AFTER the HTML is on the page
      const input = document.getElementById('oneFunFact');
      const output = document.getElementById('funFactOutput');
      const button = document.getElementById('postBtn');

      if (!input || !output || !button) {
        throw new Error('OutsideFormTest elements not found. Check IDs in OutsideFormTest.html');
      }

      button.addEventListener('click', () => {
        output.textContent = input.value.trim();
      });
    })
    .catch((err) => console.error('Failed to load OutsideFormTest:', err));
</script>
-->