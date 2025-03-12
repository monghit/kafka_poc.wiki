import React from "react";

const Footer = () => {
  const currentYear = new Date().getFullYear();
  
  const links = [
    { name: "GitHub", url: "https://github.com/tuusuario" },
    { name: "LinkedIn", url: "https://linkedin.com/in/tuusuario" },
    { name: "Twitter", url: "https://twitter.com/tuusuario" }
  ];

  return (
    <footer className="bg-gray-900 text-white py-4 text-center mt-8">
      <div className="container mx-auto flex flex-col items-center">
        <p className="text-sm">&copy; {currentYear} - Todos los derechos reservados</p>
        <div className="flex space-x-4 mt-2">
          {links.map((link, index) => (
            <a
              key={index}
              href={link.url}
              target="_blank"
              rel="noopener noreferrer"
              className="text-gray-400 hover:text-white transition"
            >
              {link.name}
            </a>
          ))}
        </div>
      </div>
    </footer>
  );
};

export default Footer;