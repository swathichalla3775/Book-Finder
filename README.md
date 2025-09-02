import "./styles.css";

import React, { useState } from "react";

function App() {
  const [query, setQuery] = useState("");
  const [books, setBooks] = useState([]);
  const [error, setError] = useState("");

  const searchBooks = async () => {
    if (!query) return;
    try {
      const response = await fetch(
        `https://openlibrary.org/search.json?title=${query}`
      );
      const data = await response.json();
      if (data.docs.length === 0) {
        setError("No books found.");
        setBooks([]);
      } else {
        setError("");
        setBooks(data.docs.slice(0, 10)); // show first 10
      }
    } catch (err) {
      setError("Something went wrong.");
    }
  };

  return (
    <div className="p-6 max-w-xl mx-auto">
      <h1 className="text-3xl font-bold mb-4">📚 Book Finder</h1>
      <div className="flex mb-4">
        <input
          type="text"
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Enter book title"
          className="border p-2 flex-grow mr-2 rounded"
        />
        <button
          onClick={searchBooks}
          className="bg-blue-500 text-white px-4 py-2 rounded"
        >
          Search
        </button>
      </div>

      {error && <p className="text-red-500">{error}</p>}

      <div className="grid grid-cols-2 gap-4">
        {books.map((book, index) => (
          <div key={index} className="border p-2 rounded shadow">
            {book.cover_i ? (
              <img
                src={`https://covers.openlibrary.org/b/id/${book.cover_i}-M.jpg`}
                alt={book.title}
                className="w-full h-40 object-cover mb-2"
              />
            ) : (
              <div className="w-full h-40 bg-gray-200 flex items-center justify-center mb-2">
                No Cover
              </div>
            )}
            <h3 className="font-semibold">{book.title}</h3>
            <p className="text-sm text-gray-600">{book.author_name?.[0]}</p>
          </div>
        ))}
      </div>
    </div>
  );
}

export default App;
