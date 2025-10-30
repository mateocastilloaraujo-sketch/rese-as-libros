
import React, { useEffect, useState } from "react";

// Simple single-file React app for a book review site
// - Uses Tailwind CSS classes for styling
// - Stores data in localStorage (no backend) so you can test and publish as static site
// - Features: add book, add review, view reviews, search, filter by rating, average rating

export default function BookReviewApp() {
  const [books, setBooks] = useState(() => {
    try {
      const raw = localStorage.getItem("bookReviews_books_v1");
      return raw ? JSON.parse(raw) : sampleBooks();
    } catch (e) {
      return sampleBooks();
    }
  });

  const [query, setQuery] = useState("");
  const [minRating, setMinRating] = useState(0);
  const [selectedBookId, setSelectedBookId] = useState(null);

  useEffect(() => {
    localStorage.setItem("bookReviews_books_v1", JSON.stringify(books));
  }, [books]);

  function addBook({ title, author, description }) {
    const newBook = {
      id: Date.now().toString(),
      title: title.trim(),
      author: author.trim(),
      description: description.trim(),
      reviews: [],
      createdAt: new Date().toISOString(),
    };
    setBooks((s) => [newBook, ...s]);
    setSelectedBookId(newBook.id);
  }

  function addReview(bookId, { name, rating, text }) {
    setBooks((prev) =>
      prev.map((b) =>
        b.id === bookId
          ? {
              ...b,
              reviews: [
                {
                  id: Date.now().toString(),
                  name: name.trim() || "Anónimo",
                  rating: Number(rating),
                  text: text.trim(),
                  createdAt: new Date().toISOString(),
                },
                ...b.reviews,
              ],
            }
          : b
      )
    );
  }

  function averageRating(book) {
    if (!book.reviews || book.reviews.length === 0) return 0;
    const sum = book.reviews.reduce((a, r) => a + Number(r.rating), 0);
    return Math.round((sum / book.reviews.length) * 10) / 10;
  }

  function filteredBooks() {
    const q = query.toLowerCase().trim();
    return books.filter((b) => {
      const matchesQuery =
        b.title.toLowerCase().includes(q) || b.author.toLowerCase().includes(q) || b.description.toLowerCase().includes(q);
      const matchesRating = averageRating(b) >= Number(minRating);
      return matchesQuery && matchesRating;
    });
  }

  function sampleBooks() {
    return [
      {
        id: "b1",
        title: "Cien Años de Soledad",
        author: "Gabriel García Márquez",
        description: "Novela emblemática del realismo mágico, narra la historia de la familia Buendía en Macondo.",
        reviews: [
          { id: "r1", name: "Lucía", rating: 5, text: "Impresionante mezcla de mito y vida cotidiana.", createdAt: new Date().toISOString() },
        ],
        createdAt: new Date().toISOString(),
      },
      {
        id: "b2",
        title: "El Principito",
        author: "Antoine de Saint-Exupéry",
        description: "Un cuento poético que explora la amistad, la soledad y el sentido de la vida.",
        reviews: [],
        createdAt: new Date().toISOString(),
      },
    ];
  }

  return (
    <div className="min-h-screen bg-gray-50 p-6 font-sans">
      <div className="max-w-6xl mx-auto">
        <header className="mb-6">
          <h1 className="text-3xl font-bold">Reseñas de Libros</h1>
          <p className="text-gray-600">Publica y lee reseñas de libros. Sin registros: cualquier persona puede leer y publicar aquí.</p>
        </header>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <div className="lg:col-span-1 bg-white p-4 rounded-2xl shadow-sm">
            <AddBookForm onAdd={addBook} />

            <div className="mt-6">
              <h3 className="font-semibold">Buscar</h3>
              <input value={query} onChange={(e) => setQuery(e.target.value)} placeholder="Título, autor o palabra..." className="mt-2 w-full rounded-md border p-2" />

              <h3 className="font-semibold mt-4">Filtrar por calificación mínima</h3>
              <select value={minRating} onChange={(e) => setMinRating(e.target.value)} className="mt-2 w-full rounded-md border p-2">
                <option value={0}>Todas</option>
                <option value={1}>1 ⭐ y más</option>
                <option value={2}>2 ⭐ y más</option>
                <option value={3}>3 ⭐ y más</option>
                <option value={4}>4 ⭐ y más</option>
                <option value={5}>5 ⭐</option>
              </select>

              <p className="text-xs text-gray-500 mt-3">Los datos se guardan en tu navegador. Para publicar públicamente necesitarás subir estos archivos a un hosting (Netlify, Vercel, GitHub Pages, etc.).</p>
            </div>
          </div>

          <main className="lg:col-span-2">
            <div className="bg-white p-4 rounded-2xl shadow-sm">
              <h2 className="text-xl font-semibold mb-4">Libros</h2>

              <div className="space-y-4">
                {filteredBooks().length === 0 && <p className="text-gray-500">No hay libros que coincidan con tu búsqueda.</p>}
                {filteredBooks().map((book) => (
                  <article key={book.id} className="border rounded-lg p-4 hover:shadow">
                    <div className="flex justify-between items-start">
                      <div>
                        <h3 className="text-lg font-bold">{book.title}</h3>
                        <p className="text-sm text-gray-600">{book.author}</p>
                        <p className="mt-2 text-sm text-gray-700">{book.description}</p>
                      </div>

                      <div className="text-right">
                        <div className="text-sm text-gray-500">Promedio</div>
                        <div className="text-2xl font-semibold">{averageRating(book) || "—"}</div>
                        <div className="text-xs text-gray-500">{book.reviews.length} reseñas</div>
                      </div>
                    </div>

                    <div className="mt-4 flex gap-2">
                      <button onClick={() => setSelectedBookId(book.id === selectedBookId ? null : book.id)} className="px-3 py-1 rounded-md border">{selectedBookId === book.id ? "Ocultar reseñas" : "Ver reseñas"}</button>
                      <button onClick={() => setSelectedBookId(book.id)} className="px-3 py-1 rounded-md bg-blue-600 text-white">Añadir reseña</button>
                    </div>

                    {selectedBookId === book.id && (
                      <div className="mt-4">
                        <ReviewList book={book} onAddReview={(data) => addReview(book.id, data)} />
                      </div>
                    )}
                  </article>
                ))}
              </div>
            </div>
          </main>
        </div>

        <footer className="mt-8 text-center text-sm text-gray-500">Creado con ❤️ — Proyecto estático (usa hosting para hacerlo público)</footer>
      </div>
    </div>
  );
}

function AddBookForm({ onAdd }) {
  const [title, setTitle] = useState("");
  const [author, setAuthor] = useState("");
  const [description, setDescription] = useState("");

  function submit(e) {
    e.preventDefault();
    if (!title.trim() || !author.trim()) return alert("Título y autor son obligatorios");
    onAdd({ title, author, description });
    setTitle("");
    setAuthor("");
    setDescription("");
  }

  return (
    <form onSubmit={submit} className="space-y-3">
      <h3 className="font-semibold">Añadir libro</h3>
      <input value={title} onChange={(e) => setTitle(e.target.value)} placeholder="Título" className="w-full rounded-md border p-2" />
      <input value={author} onChange={(e) => setAuthor(e.target.value)} placeholder="Autor" className="w-full rounded-md border p-2" />
      <textarea value={description} onChange={(e) => setDescription(e.target.value)} placeholder="Descripción breve" className="w-full rounded-md border p-2" rows={3} />
      <button type="submit" className="w-full rounded-md bg-green-600 text-white py-2">Crear libro</button>
    </form>
  );
}

function ReviewList({ book, onAddReview }) {
  const [name, setName] = useState("");
  const [rating, setRating] = useState(5);
  const [text, setText] = useState("");

  function submit(e) {
    e.preventDefault();
    if (!text.trim()) return alert("Escribe tu reseña antes de publicar");
    onAddReview({ name, rating, text });
    setName("");
    setRating(5);
    setText("");
  }

  return (
    <div className="border-t pt-4">
      <form onSubmit={submit} className="space-y-2">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-2">
          <input value={name} onChange={(e) => setName(e.target.value)} placeholder="Tu nombre (opcional)" className="rounded-md border p-2" />
          <select value={rating} onChange={(e) => setRating(e.target.value)} className="rounded-md border p-2">
            <option value={5}>5 ⭐</option>
            <option value={4}>4 ⭐</option>
            <option value={3}>3 ⭐</option>
            <option value={2}>2 ⭐</option>
            <option value={1}>1 ⭐</option>
          </select>
          <div className="text-sm text-gray-500 p-2">Tu reseña será visible públicamente y se guarda localmente en tu navegador.</div>
        </div>

        <textarea value={text} onChange={(e) => setText(e.target.value)} placeholder="Escribe tu reseña..." className="w-full rounded-md border p-2" rows={3} />
        <div className="flex gap-2">
          <button type="submit" className="px-4 py-2 rounded-md bg-blue-600 text-white">Publicar reseña</button>
        </div>
      </form>

      <div className="mt-4 space-y-3">
        {book.reviews.length === 0 && <p className="text-gray-500">Aún no hay reseñas. ¡Sé el primero!</p>}
        {book.reviews.map((r) => (
          <div key={r.id} className="p-3 border rounded-md">
            <div className="flex justify-between items-center">
              <div className="font-semibold">{r.name || "Anónimo"}</div>
              <div className="text-sm">{r.rating} ⭐</div>
            </div>
            <div className="text-xs text-gray-500">{new Date(r.createdAt).toLocaleString()}</div>
            <p className="mt-2">{r.text}</p>
          </div>
        ))}
      </div>
    </div>
  );
}
