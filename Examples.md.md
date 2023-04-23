1.Creating a new page:

import React, { useState } from 'react';
import { createPage } from 'react-elite-wiki';

const NewPage = () => {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    createPage({ title, content });
    setTitle('');
    setContent('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" value={title} onChange={(e) => setTitle(e.target.value)} />
      <textarea value={content} onChange={(e) => setContent(e.target.value)} />
      <button type="submit">Create Page</button>
    </form>
  );
};

2.Adding a new section to a page:

import React, { useState } from 'react';
import { addSection } from 'react-elite-wiki';

const NewSection = ({ pageId }) => {
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    addSection({ pageId, title, content });
    setTitle('');
    setContent('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="text" value={title} onChange={(e) => setTitle(e.target.value)} />
      <textarea value={content} onChange={(e) => setContent(e.target.value)} />
      <button type="submit">Add Section</button>
    </form>
  );
};


3.Displaying a list of pages:

import React from 'react';
import { usePages } from 'react-elite-wiki';

const PageList = () => {
  const pages = usePages();

  return (
    <ul>
      {pages.map((page) => (
        <li key={page.id}>{page.title}</li>
      ))}
    </ul>
  );
};



