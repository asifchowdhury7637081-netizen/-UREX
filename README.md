# -UREXimport { useEffect, useState } from "react"; import { Card, CardContent } from "@/components/ui/card"; import { Button } from "@/components/ui/button";

export default function AurexStore() { const [page, setPage] = useState("home"); const [products, setProducts] = useState([]);

const [form, setForm] = useState({ name: "", price: "", model: "", delivery: "" });

// Load products useEffect(() => { const data = localStorage.getItem("aurex_products"); if (data) setProducts(JSON.parse(data)); }, []);

// Save products const saveProducts = (items) => { localStorage.setItem("aurex_products", JSON.stringify(items)); setProducts(items); };

const addProduct = () => { if (!form.name || !form.price) return;

const newProduct = {
  id: Date.now(),
  ...form
};

const updated = [...products, newProduct];
saveProducts(updated);

setForm({ name: "", price: "", model: "", delivery: "" });

};

const deleteProduct = (id) => { const updated = products.filter((p) => p.id !== id); saveProducts(updated); };

return ( <div className="min-h-screen bg-black text-white p-6"> {/* NAV */} <div className="flex gap-4 mb-6"> <Button onClick={() => setPage("home")}>Home</Button> <Button onClick={() => setPage("admin")}>Admin Panel</Button> </div>

{/* HOME PAGE */}
  {page === "home" && (
    <div>
      <h1 className="text-4xl font-bold mb-6">AUREX STORE</h1>

      {products.length === 0 ? (
        <p className="text-gray-400">No products added yet.</p>
      ) : (
        <div className="grid md:grid-cols-3 gap-4">
          {products.map((p) => (
            <Card key={p.id} className="bg-gray-900">
              <CardContent className="p-4">
                <h2 className="text-xl font-semibold">{p.name}</h2>
                <p>💰 Price: {p.price}</p>
                <p>📦 Model: {p.model}</p>
                <p>🚚 Delivery: {p.delivery}</p>
              </CardContent>
            </Card>
          ))}
        </div>
      )}
    </div>
  )}

  {/* ADMIN PAGE */}
  {page === "admin" && (
    <div>
      <h1 className="text-3xl font-bold mb-4">Admin Panel</h1>

      <div className="grid gap-2 max-w-md">
        <input
          placeholder="Product Name"
          className="p-2 text-black"
          value={form.name}
          onChange={(e) => setForm({ ...form, name: e.target.value })}
        />
        <input
          placeholder="Price"
          className="p-2 text-black"
          value={form.price}
          onChange={(e) => setForm({ ...form, price: e.target.value })}
        />
        <input
          placeholder="Model"
          className="p-2 text-black"
          value={form.model}
          onChange={(e) => setForm({ ...form, model: e.target.value })}
        />
        <input
          placeholder="Delivery Time"
          className="p-2 text-black"
          value={form.delivery}
          onChange={(e) => setForm({ ...form, delivery: e.target.value })}
        />

        <Button onClick={addProduct}>Add Product</Button>
      </div>

      <div className="mt-6">
        <h2 className="text-xl mb-2">Manage Products</h2>
        {products.map((p) => (
          <div key={p.id} className="flex justify-between bg-gray-800 p-2 mb-2">
            <span>{p.name}</span>
            <Button onClick={() => deleteProduct(p.id)}>Delete</Button>
          </div>
        ))}
      </div>
    </div>
  )}
</div>

); }
